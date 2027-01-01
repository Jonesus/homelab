# `*.internal` for LAN-only service hostnames

This document describes how the `<svc>.internal` setup works and the one-time
manual steps needed to activate it.

`.internal` is reserved by ICANN (July 2024) for private internal use, in the
same spirit as `home.arpa` but easier to type. It will never resolve on the
public DNS, but that alone does not keep these hosts private: the router
forwards 80/443 on the public address to the same ingress-nginx, and nginx
routes by the Host header the client sends. Anyone on the internet can send
`Host: argo.internal` to the public address.

What does keep them private is ingress-nginx's source allowlist on every
LAN-only Ingress (the `*.internal` ones, the legacy `argo.home` / `hass.home`,
`adguard.boiss.it` and Vaultwarden's admin). Each such Ingress carries the label
`ingress.boiss.it/lan-only: "true"`, and its kustomization lists the component
[`components/lan-only`](../components/lan-only/kustomization.yaml), which turns
the label into

```yaml
nginx.ingress.kubernetes.io/allowlist-source-range: "192.168.1.0/24,192.168.20.0/24,10.244.0.0/16"
```

The servers network, the trusted VLAN and the pod range; anything else
(including the iot VLAN, 192.168.30.0/24) gets a 403. The range lives only in
that component; homelab-private uses it as a remote component
(`https://github.com/Jonesus/homelab//components/lan-only?ref=main`). **The
label without the component does nothing and leaves the Ingress public.**

It only works because the ingress-nginx Service has `externalTrafficPolicy:
Local` (see `ingress-nginx/app.yaml`): with `Cluster`, the Service proxy SNATs
every outside request to a node address in 192.168.1.0/24 and the allowlist lets
the whole internet through. No IPv6 range: the ingress has only an IPv4 address
and the `*.internal` rewrite answers only A records.

## Architecture

```
LAN client (laptop, phone)
   │
   │ DNS query "calibre.internal"
   ▼
AdGuard Home @ 192.168.1.209  (DHCP-advertised primary resolver)
   │  wildcard rewrite *.internal → 192.168.1.208
   ▼
ingress-nginx LoadBalancer @ 192.168.1.208
   │  routes by Host header
   ▼
Service in cluster
```

DNS resolution: AdGuard runs in the cluster on a pinned LoadBalancer IP
(`192.168.1.209`). MikroTik DHCP advertises that IP as the primary resolver
and the router (`192.168.1.1`) as a fallback so a cluster outage does not kill
LAN DNS. The router also carries a mirror of the `*.internal` wildcard (see
`homenet/mikrotik/dns.tf`) so that clients which sticky-switch to the fallback
resolver — systemd-resolved does this readily — still get answers for
`.internal` hostnames instead of NXDOMAIN.

TLS: each `.internal` Ingress sets `nginx.ingress.kubernetes.io/ssl-redirect:
"false"` so plain HTTP works without a redirect. HTTPS is also served — every
Ingress carries a cert from the in-cluster self-signed `internal-ca`
ClusterIssuer. Browsers will show a "Not Secure" warning on HTTPS until the
root cert is trusted on each device (see *Trusting the CA* below). Public
services keep their existing Let's Encrypt certs on `*.boiss.it` unchanged.

## Manual setup steps (one-time)

### 1. Apply Kubernetes changes

```bash
# Either let ArgoCD sync, or apply manually:
kubectl apply -k public/infrastructure/cert-manager/resources
kubectl apply -k public/infrastructure/adguard
kubectl apply -k public/apps/internal-ingresses
# plus the per-app kustomizations that gained ingress-internal.yaml
```

### 2. Add the `*.internal` wildcard rewrite in AdGuard

> The router carries the same wildcard via `homenet/mikrotik/dns.tf` (applied
> in step 3 below), so the mapping ends up in two places. Keep them in sync
> if the ingress LB IP ever moves.

AdGuard's config is stored on a PVC and managed via the admin UI, so this is
not in code:

1. Open <https://adguard.boiss.it> → **Filters** → **DNS rewrites**.
2. Add a new rewrite:
   - Domain: `*.internal`
   - Answer: `192.168.1.208`  (the ingress-nginx LoadBalancer IP)
3. Save.

Test from any client already using AdGuard for DNS:

```bash
dig calibre.internal @192.168.1.209
# ;; ANSWER SECTION:
# calibre.internal.   ...   IN  A  192.168.1.208
```

#### Rate limit (also PVC-only)

AdGuard sees real client IPs, and the default `ratelimit: 20` with
`ratelimit_subnet_len_ipv4: 24` puts the whole LAN in one 20 qps bucket (about
half of a 20-way parallel burst timed out). `AdGuardHome.yaml` on the PVC now
has `ratelimit: 300` and `ratelimit_subnet_len_ipv4: 32`, so each client gets
its own 300 qps. Don't put CIDRs in `ratelimit_whitelist`: v0.107.79 accepts
only single IPs there and refuses to start if it sees a CIDR.

### 3. Apply MikroTik DHCP changes

```bash
cd homenet/mikrotik
tofu apply
```

Existing leases keep their old DNS (`192.168.1.1` only) until renewed.
Either wait out the 1‑day lease, run `ipconfig /renew` (Windows) /
`sudo dhclient -r && sudo dhclient` (Linux) / toggle Wi‑Fi (macOS, iOS,
Android), or reboot the device. Confirm with:

```bash
# On a LAN client:
scutil --dns | grep nameserver  # macOS
resolvectl status                # Linux (systemd-resolved)
```

You should see `192.168.1.209` first.

### 4. Trust the internal CA root (per device)

Without this, browsers will show a "Not Secure" warning on `*.internal`.
The certs themselves are valid — they're just signed by a CA your device
doesn't know yet.

Export the root cert:

```bash
kubectl -n cert-manager get secret internal-ca-tls \
  -o jsonpath='{.data.ca\.crt}' | base64 -d > internal-ca.crt
```

Install on each device:

| Device | How |
|---|---|
| **macOS** | Double-click `internal-ca.crt` → Keychain Access → System keychain → set to "Always Trust" |
| **iOS** | AirDrop the file → Settings → General → VPN & Device Management → install profile → Settings → General → About → Certificate Trust Settings → enable for the new root |
| **Linux** | `sudo cp internal-ca.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates` |
| **Windows** | Double-click → Install Certificate → Local Machine → Trusted Root Certification Authorities |
| **Firefox** | Has its own trust store: Settings → Privacy & Security → Certificates → View Certificates → Authorities → Import |
| **Android** | Settings → Security → Encryption & credentials → Install a certificate → CA certificate |

You can also skip this step and accept the browser warning per‑service.

## Adding a new service

For a new kustomize-managed app, drop an `ingress-internal.yaml` next to the
existing `ingress.yaml`, reference it from `kustomization.yaml`, and make sure
that kustomization lists `components/lan-only` (relative path) under
`components:`. Pattern:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <svc>-ingress-internal
  namespace: <ns>
  labels:
    ingress.boiss.it/lan-only: "true"
  annotations:
    cert-manager.io/cluster-issuer: "internal-ca"
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  ingressClassName: nginx
  tls:
    - secretName: <svc>-internal-tls
      hosts:
        - <svc>.internal
  rules:
    - host: <svc>.internal
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <svc>
                port:
                  name: http
```

For Helm-managed apps (where the chart owns the primary Ingress), add the
`.internal` Ingress under [public/apps/internal-ingresses/](../apps/internal-ingresses/)
instead and list it in that directory's `kustomization.yaml`.

DNS resolves automatically via the `*.internal` wildcard rewrite — no per-service
DNS work required.

## Hostname registry

| Service | Public | Internal |
|---|---|---|
| AdGuard | `adguard.boiss.it` | `adguard.internal` |
| ArgoCD | `argo.home` | `argo.internal` |
| Calibre | `calibre.boiss.it` | `calibre.internal` |
| Holvi proxy | `holvi.boiss.it` | `holvi.internal` |
| Home Assistant | `hassio.boiss.it`, `hass.home` | `hass.internal` |
| Immich | `immich.boiss.it`, `kuvat.palosuo.fi` | `immich.internal` |
| Miniflux | `rss.boiss.it` | `rss.internal` |
| Paperless | `paperless.boiss.it` | `paperless.internal` |
| Pilke API | `api.pilke.app` | `pilke.internal` |
| Taulu | `taulu.boiss.it` | `taulu.internal` |
| Vaultwarden | `vault.boiss.it` | `vault.internal` |

The legacy `argo.home` / `hass.home` hostnames still resolve via the existing
Ingresses and can be removed once `.internal` is verified working.
