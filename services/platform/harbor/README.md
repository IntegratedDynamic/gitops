# harbor

The platform's container registry ([goharbor/harbor](https://goharbor.io)).
Image blobs and manifests live in Object Storage (the `harbor` bucket,
infrastructure repo `03-storage`), so they outlive the cluster; the one volume is
Harbor's PostgreSQL (projects, users, robots, and the repository/artifact index
that makes the blobs visible).

| Chart | What | Deployed by (infrastructure repo) |
| --- | --- | --- |
| `restore/` | brings the PostgreSQL volume back from Velero on a fresh cluster | `harbor-apps`, wave 0 |
| `secret/` | ESO-generated secrets pushed to OpenBao + the Secret Harbor reads | `harbor-apps`, wave 1 |
| `chart/` | upstream `goharbor/harbor` + PostgreSQL + token-signing certificate | `harbor-apps`, wave 2 |
| `gateway/` | `harbor.<domain>` route, no request deadline | `networking-resources-apps`, wave 1 |

- URL: `https://harbor.staging.scalepack.fr`
- Login: authentik OIDC (client `harbor`, infra repo `14-sso/managed`); the OIDC
  setting itself, the projects and the robot accounts are NOT in this repo: they are
  Terraform, applied by a Crossplane Workspace (not written yet).
- Break-glass admin: user `admin`, password in OpenBao
  `kv/apps/harbor/eso-generated` (`HARBOR_ADMIN_PASSWORD`).
- Not enabled: Trivy (vulnerability scanning), metrics.

## Data and backups

- **Images**: S3, never expire (bucket without lifecycle expiry), Harbor's own garbage
  collection removes unreferenced blobs.
- **Database**: Velero snapshots `data-harbor-postgres-0` every 4 hours, kept 60
  days (schedule `harbor-data`), restored by `harbor-restore` before PostgreSQL would
  create an empty volume. A snapshot is crash-consistent and up to 4 hours old: an
  image pushed after it is gone from the index after a restore (its blobs stay in S3
  as orphans). Push it again; GitHub's registry keeps a copy of every image built by CI.
- **Secrets**: `secretKey` encrypts values in the database. Never rotate it once Harbor
  holds data.

## Upgrading

One minor version at a time (read the upstream changelog; Harbor migrates its schema at
start). Take a backup first:

```bash
kubectl --context <ctx> exec -n velero deploy/velero -c velero -- \
  /velero backup create --from-schedule velero-harbor-data --wait
```
