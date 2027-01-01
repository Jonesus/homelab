# Garage, backup store

A second single-node Garage, holding one thing: `pilke-postgres`'s WAL archive and
base backups, written by the CloudNativePG Barman Cloud plugin
(`infrastructure/cnpg-barman-cloud`) and configured in
`apps/pilke/prerequisites/backup/`.

It exists because of where its volume is. This cluster has two NAS boxes:

| | Address | What the cluster uses it for |
|---|---|---|
| **TrueNAS** | 192.168.1.111 (pool `ssdpool`)¹ | every dynamic volume: democratic-csi `iscsi` (the Pilke database, `../garage`, the telemetry stores, immich, paperless and miniflux Postgres), plus the NFS target of `../backup-photos` |
| **QNAP TS-469 Pro** | 192.168.1.103 | NFS shares (`/photos`, `/cluster/calibre`, `/cluster/paperless`, `/cluster/pilke-backup`), and one iSCSI LUN, this store's metadata (`app/meta-pv.yaml`) |

¹ The address democratic-csi talks to is inside its sealed config, so .111 is the
TrueNAS's NFS address from `../backup-photos` rather than something read from the
iSCSI setup.

The database is on the TrueNAS. This store's data is on an NFS export from the
QNAP and its metadata on an iSCSI LUN on the same QNAP, so losing either box
leaves one copy. Neither NAS offers an S3 endpoint of
its own that anything here uses, which is why this is a Garage in the cluster
rather than a URL.

Same image and the same CLI as `../garage`, so that README's commands carry over
with a different namespace. Three things differ, and each is argued in the
manifest that does it: the metadata is LMDB on an **iSCSI LUN**, with **fsync
on** and snapshots every 6 hours to the NFS share (`app/configmap.yaml`),
**TLS** in front of the S3 API (`app/statefulset.yaml`), and **no web
endpoint** at all.

## Before the first sync

### 1. The directory on the QNAP

`app/data-pv.yaml` mounts `192.168.1.103:/cluster/pilke-backup`. Create it in the
same `cluster` share that calibre and paperless already use, and make it
writable by uid 1000, which is what Garage runs as. Over SSH on the QNAP:

```bash
mkdir /share/cluster/pilke-backup
chown 1000:1000 /share/cluster/pilke-backup
chmod 700 /share/cluster/pilke-backup
```

Then, in the QNAP's NFS host access settings for the `cluster` share, check that
only the cluster nodes' addresses are allowed. **That list is the only access
control on these files.** NFSv4 with `sys` auth trusts whatever uid a client
claims, so any host that may mount the share can read a complete copy of the
Pilke database out of this directory.

### 2. The secret

`prerequisites/secrets.unsealed.yaml` (gitignored), sealed with
`./create-secrets.bash`. The same two keys as `../garage`, and the same rule:
`rpc-secret` is **exactly** 32 bytes of hex or Garage refuses to start.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: garage-backup-secrets
  namespace: garage-backup
type: Opaque
stringData:
  rpc-secret: ""     # openssl rand -hex 32
  admin-token: ""    # openssl rand -base64 32
```

```bash
./apps/garage-backup/create-secrets.bash
git add apps/garage-backup/prerequisites/secrets.sealed.yaml
rm apps/garage-backup/prerequisites/secrets.unsealed.yaml
```

### 3. Turn it on

Uncomment `garage-backup/app.yaml` and `garage-backup/prerequisites.yaml` in
`apps/kustomization.yaml`, in the same commit as the sealed secret, and push.

```bash
kubectl -n garage-backup get pods            # garage-backup-0 2/2 Running
kubectl -n garage-backup get certificate     # garage-backup-tls Ready=True
```

A pod stuck in `ContainerCreating` is one of the two mounts: `kubectl -n
garage-backup describe pod garage-backup-0` names the NFS export or the iSCSI
target it could not reach. A pod that starts and exits with a permission error
on `/var/lib/garage/data` is step 1's `chown`.

## Bootstrap, once

⚠️ As with `../garage`, **nothing works until the layout is assigned**, and until
then every S3 call fails as if the credential were wrong.

```bash
G="kubectl -n garage-backup exec -it garage-backup-0 -c garage -- /garage"

$G status                                   # the node id
# The capacity must not exceed the share's free space on the QNAP; Garage
# spreads data by it and believes it.
$G layout assign -z qnap -c 150G <node-id>
$G layout apply --version 1

$G bucket create pilke-postgres
$G key create pilke-postgres
# Write includes delete, which retention needs.
$G bucket allow --read --write pilke-postgres --key pilke-postgres
```

`key create` prints a key id and a secret. They go into
`apps/pilke/prerequisites/backup/backup-s3.unsealed.yaml`, and from there
`apps/pilke/README.md` takes over. If the secret scrolled away:
`$G key info pilke-postgres --show-secret`.

## The photo mirror

`app/assets-mirror.yaml` copies Pilke's photos, the main Garage's `assets`
bucket, into `pilke-assets` here every night at 01:45 UTC. Deleted and replaced
photos are kept under `deleted/<date>/` for 30 days, then purged. Its two keys
were made once:

```bash
SRC="kubectl -n garage exec garage-0 -c garage -- /garage"
$SRC key create pilke-assets-backup
$SRC bucket allow --read assets --key pilke-assets-backup     # read-only, on purpose

$G bucket create pilke-assets
$G key create pilke-assets
$G bucket allow --read --write pilke-assets --key pilke-assets
```

Both go into `prerequisites/assets-mirror.unsealed.yaml` (gitignored) as
`RCLONE_CONFIG_SRC_ACCESS_KEY_ID`, `RCLONE_CONFIG_SRC_SECRET_ACCESS_KEY`,
`RCLONE_CONFIG_DST_ACCESS_KEY_ID` and `RCLONE_CONFIG_DST_SECRET_ACCESS_KEY`,
sealed by `./create-secrets.bash`. To run it now rather than tonight:

```bash
kubectl -n garage-backup create job --from=cronjob/assets-mirror assets-mirror-now
kubectl -n garage-backup logs -f job/assets-mirror-now
```

Admin commands such as `bucket create` and `key create` write Garage's
metadata while the archiver is writing too. Run them when nothing urgent is
being written, and check `pg_stat_archiver` afterwards.

## The metadata LUN

`app/meta-pv.yaml` is the iSCSI target `iqn.2004-04.com.qnap:ts-469pro:iscsi.garage.d3a579`,
LUN 0, on 192.168.1.103:3260, 100 GiB. The kubelet logs in with the nodes'
iscsi-tools extension and formats it as ext4 on first mount. Garage mounts it at
`/var/lib/garage-meta`, its `metadata_dir`.

⚠️ **The target's ACL on the QNAP is the only thing stopping a second host
from mounting it**, and ext4 mounted twice corrupts. In the QNAP's iSCSI
settings, allow only the three nodes' initiators:

```text
iqn.2017-11.dev.talos:bb5d71489c72c6bc92b53bef5ac5f6f7   # tupu
iqn.2017-11.dev.talos:29e59634d1e3830a076d04576e85c8bc   # hupu
iqn.2017-11.dev.talos:f7914471496ea39b49047a8b29ba2f0b   # lupu
```

### When the QNAP stalls

This has happened twice (2026-12-17 04:55 UTC, about 4 minutes; 2027-01-01
about 06:30 UTC, about 6 minutes). If the iSCSI session is down for longer than
its `recovery_tmo`, the kernel fails I/O to the LUN, ext4 remounts itself
read-only, and from then on Garage answers every write with **503 "Could not
reach quorum of 1 … LMDB: Read-only file system (os error 30)"**. It is not a
quorum or replication problem. `/health` keeps answering, so the pod stays
Ready. The WAL archive, `pilke-db-dump` and the photo mirror all fail, and
`GarageS3ServerErrors`, `PostgresWalArchiveFailing` and `BackupJobFailed` fire.

`infrastructure/iscsi-recovery-tmo` raises `recovery_tmo` from 120 s to 600 s on
every session, so a stall shorter than ten minutes now pauses I/O instead of
failing it. A longer stall still ends in a read-only filesystem, and recovery
is manual:

1. `kubectl -n garage-backup delete pod garage-backup-0`. The remount clears the
   read-only state. Writes accepted before the stall are in the LMDB, and the
   archiver resends the WAL that was refused.
2. Check the filesystem's error record from a privileged pod on that node:
   `cat /sys/fs/ext4/<dev>/errors_count`, where `<dev>` is the `sd*` whose
   `/sys/block/<dev>/device/vendor` is `QNAP`. If it is not 0, repeat
   what `03354e3` and `c982e5c` did: `replicas: 0`, e2fsck from a throwaway
   pod, then `replicas: 1`.
3. `garage status`, then a manual `pilke-db-dump` run. Check
   `pg_stat_archiver` too.

`meta/` on the NFS share is the metadata directory from before the LUN, frozen
and not read by Garage. Pointing `metadata_dir` back at `/var/lib/garage/meta`
would lose every object written since; a snapshot is the better way back.

## Restoring the metadata from a snapshot

Garage writes a snapshot of the metadata every 6 hours to `snapshots/<T>/` on
the NFS share (`/var/lib/garage/snapshots` in the pod), where `<T>` is a UTC
time such as `2026-12-17T01:52:49Z`. **A snapshot is one file,
`snapshots/<T>/db.lmdb`**, while Garage opens a directory `db.lmdb/` holding
`data.mdb`. The command on Garage's recovery page (`cp -r snapshots/<T>
db.lmdb`) produces `db.lmdb/db.lmdb`; Garage then creates an empty `data.mdb`
beside it, starts without complaint and accepts writes into an empty store
(Garage issue #1592, v2.1 and later). The steps that work:

1. Stop Garage: `replicas: 0` in `app/statefulset.yaml`, pushed, and wait until
   `garage-backup-0` is gone. Use git, not `kubectl scale`, or Argo scales it
   back.
2. A throwaway pod as uid/gid 1000 mounting `garage-backup-meta` at `/new` and
   `garage-backup-data` at `/old`. In it:

   ```sh
   cd /new
   ls /old/snapshots/                 # pick <T>
   mv db.lmdb db.lmdb.bak             # keeps the broken one, lock.mdb included
   mkdir db.lmdb
   cp /old/snapshots/<T>/db.lmdb db.lmdb/data.mdb
   ```

3. Delete the pod, set `replicas: 1`, push. The log should say it opened LMDB
   at `/var/lib/garage-meta/db.lmdb`, `garage status` should show the same
   node id, and `garage bucket list` the buckets.
4. Everything written after `<T>` is gone from the metadata, and its blocks on
   the share are orphaned. Take a fresh base backup of `pilke-postgres` and run
   the photo mirror (above) so both are whole again. Delete `db.lmdb.bak` once
   the store is trusted.

## What this is not

- **Not offsite.** Both boxes are in the same building, so a fire, a theft or a
  lightning strike takes both copies. The audit's recommendation is an EU
  object store as a third copy; the cheapest step from here is a nightly
  `rclone sync` of this bucket to one, through an `rclone crypt` remote so the
  provider holds ciphertext.
- **Not encrypted at rest, by Garage or by barman-cloud.** Whatever protects
  these files on the QNAP's disks is the QNAP's volume encryption, and whether
  that volume was created encrypted is not recorded anywhere. Check it in
  Storage & Snapshots. The same objects cross the LAN in the clear between this
  pod and the NAS (NFSv4 `sys`). The TLS listener here covers only the other
  hop, from the database's pod to this one.

  The fix for both at once is **SSE-C**: Garage encrypts every object with a
  key the client sends, so the NFS traffic and the disks see ciphertext. Garage
  implements it, and the Barman Cloud plugin's upstream has merged
  `s3Credentials.sseCustomerKey`, but the plugin release pinned in
  `infrastructure/cnpg-barman-cloud/app.yaml` (v0.15.1) does not have it yet. When
  a release does: seal a 32-byte key, keep a copy in the password manager
  (**without it the backups are unreadable, and it must not live only in this
  cluster**), and start a fresh `destinationPath`, since a key cannot change
  under existing objects. The TLS listener already exists because the key
  travels in a request header.
- **Not immutable.** Garage has no object versioning or object lock, and the
  key that writes the backups can also delete them, because retention has to.
  Anything holding that key, or `admin-token`, can erase them. The NetworkPolicy
  in `app/network-policy.yaml` is what limits who could try.
- **Not replicated.** One node, `replication_factor = 1`, so durability is the
  QNAP's RAID. The TS-469 Pro is a 2012 model, so check whether its firmware
  still receives security updates; either way, keep its admin interface off the
  internet and its NFS host list tight.
