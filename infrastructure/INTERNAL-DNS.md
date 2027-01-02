# `*.internal` for LAN-only service hostnames

`.internal` is reserved by ICANN (July 2024) for private internal use, in the
same spirit as `home.arpa` but easier to type. It never resolves on the public
DNS. Every cluster site has a `<svc>.internal` name; some also have a public
one (the registry at the bottom).

## How it works (since 2027-01-02: Cilium Gateway API)

```
LAN client (servers network, trusted VLAN)
   │ DNS "calibre.internal"
   ▼
router DNS @ 192.168.1.1 / .20.1   wildcard *.internal → 192.168.1.208
   │                               (homenet/mikrotik/dns.tf)
   ▼
Gateway `internal` @ 192.168.1.208 (infrastructure/gateway, Cilium's Envoy)
   │ one HTTPS listener per hostname (internal-ca certificate), plain HTTP too
   ▼
HTTPRoute `<app>-internal` in the app's namespace → Service
```

Internet-facing sites go through a separate Gateway, `public` @ 192.168.1.215,
which is where the router forwards 80/443 (`cluster_ingress_ip` in
homenet/mikrotik). The two Gateways have separate listeners: a request to the
public address with `Host: argo.internal` matches nothing there.

**What keeps `*.internal` private is topology, not an allowlist.** The Gateway
has no source-address match (ingress-nginx's `components/lan-only` allowlist is
gone with it):

- the router never forwards anything from the internet to .208;
- the iot VLAN may reach the services range, but the router drops iot →
  192.168.1.208 tcp 80/443 (`forward_iot_no_internal_gateway`, homenet
  vlans.tf, vlan-plan §6);
- pods can reach .208 (as they could reach nginx).

So **never attach a LAN-only route to the `public` Gateway.** A route is public
exactly when its parentRef is `public`. Vaultwarden's admin page shows the
pattern for "public site, LAN-only path": the public route redirects `/admin`
to `vault.internal` instead of serving it.

TLS: each `.internal` listener gets a certificate from the in-cluster
`internal-ca` ClusterIssuer (cert-manager's gateway-shim, from the
`cert-manager.io/cluster-issuer` annotation on the Gateway). Plain HTTP on port
80 is served too, without a redirect, for clients that don't trust the CA.

Client addresses: Envoy appends the peer to `X-Forwarded-For` and every route
sets `X-Real-IP` to it; the LB Services are `externalTrafficPolicy: Cluster`
and still keep the client address (the announcing node's Envoy terminates).

## Adding a new service

1. A listener on the Gateway, in `infrastructure/gateway/resources/`:
   `gateway-internal.yaml` for `<svc>.internal` (and `gateway-public.yaml` for a
   public name; cert-manager issues a Let's Encrypt certificate via HTTP-01
   through the public Gateway):

   ```yaml
       - name: <svc>-internal
         hostname: <svc>.internal
         protocol: HTTPS
         port: 443
         tls:
           mode: Terminate
           certificateRefs:
             - name: <svc>-internal-tls
         allowedRoutes:
           namespaces:
             from: All
   ```

2. An HTTPRoute next to the app (`httproute.yaml`, listed in its
   kustomization), or in [apps/internal-ingresses/](../apps/internal-ingresses/)
   for a Helm chart that renders no HTTPRoute:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: <svc>-internal
     namespace: <ns>
   spec:
     parentRefs:
       - name: internal
         namespace: gateway
     hostnames:
       - <svc>.internal
     rules:
       - backendRefs:
           - name: <svc>
             port: <service port>
         filters:
           - type: RequestHeaderModifier
             requestHeaderModifier:
               set:
                 - name: X-Real-IP
                   value: "%DOWNSTREAM_REMOTE_ADDRESS_WITHOUT_PORT%"
   ```

3. Under the namespace's default deny, a CiliumNetworkPolicy admitting the
   Gateways' Envoy (entity `ingress`) on the pod port (see any
   `*-from-gateway` policy).

DNS needs nothing (the wildcard). A public name also gets its record from
external-dns (HTTPRoute source, `boiss.it` and `pilke.app`).

Limits to know: Envoy closes a stream idle for 300 s
(`envoy.streamIdleTimeoutDurationSeconds`, Cilium Helm values); there is no
request-body cap and no rate limiting at the Gateway.

## Trusting the internal CA (per device)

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

## Hostname registry

| Service | Public (`public` Gateway) | Internal (`internal` Gateway) |
|---|---|---|
| AdGuard (being retired) | — | `adguard.internal` |
| Argo CD | — | `argo.internal` |
| Calibre | `calibre.boiss.it` | `calibre.internal` |
| ESPHome | — | `esphome.internal` |
| Frame art | — | `frame.internal` |
| ha-mcp | — | `ha-mcp.internal` |
| Home Assistant | `hassio.boiss.it` | `hass.internal` |
| HA zone configurator | — | `hass-zones.internal` |
| Immich | `immich.boiss.it`, `kuvat.palosuo.fi` (DNS by hand) | `immich.internal` |
| Jellyfin | `jelly.boiss.it` | `jelly.internal` |
| Miniflux | `rss.boiss.it` | `rss.internal` |
| Paperless | `paperless.boiss.it` | `paperless.internal` |
| Pilke API | `api.pilke.app` | `pilke.internal` |
| Pilke Grafana | — | `pilke-o11y.internal` |
| Prowlarr / Radarr / Sonarr / Transmission | — | `prowlarr` / `radarr` / `sonarr` / `trans` `.internal` |
| rethink | — | `rethink.internal` |
| Taulu | `taulu.boiss.it` (also plain HTTP) | `taulu.internal` |
| Vaultwarden | `vault.boiss.it` (`/admin` → `vault.internal`) | `vault.internal` |

Dropped 2027-01-02 with ingress-nginx: `argo.home`, `hass.home`,
`adguard.boiss.it`, and the public `prowlarr`/`radarr`/`sonarr`/`trans`
`.boiss.it` names.
