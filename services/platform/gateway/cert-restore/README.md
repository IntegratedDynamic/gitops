# cert-restore

## The "first init" chicken-and-egg — restore hooks need a backup to already exist

This chart and `services/platform/monitoring/grafana-restore` (and,
separately, `services/platform/openbao/init` — a different mechanism, not
Velero-backed) share the same shape: wait for a Velero `Backup` labeled with
the schedule they care about, then restore it, before the consumer domain
that actually needs the restored data (`gateway-config`, `grafana`) gets its
own Application created — enforced via a real Terraform-level wait
(`module.wait_restore_healthy` in the infra repo's `10-cluster/scaleway/argocd.tf`),
not an ArgoCD PreSync hook (see `templates/job.yaml` for why that changed
2026-08-27). The restore script's own budget (`templates/configmap.yaml`,
~25 minutes) is designed to fail *open*, not closed — if no backup ever
shows up, it gives up and lets this domain report Healthy with fresh/empty
state rather than blocking forever.

That Terraform-level wait alone does not order the restore before the
certificate (a new one was ordered on 2026-11-30 while the restore was still
running). `gateway-config` therefore waits for this chart's Job itself, in an
early sync wave (`../config/templates/wait-cert-restore.yaml`).

The script waits for Velero's first sync of the bucket to finish
(`BackupStorageLocation` `Available` + `lastSyncedTime`), then restores, by name,
the newest `Completed` backup of the schedule by `status.startTimestamp`. So "no
backup yet" (synced, nothing there: exits at once) is told apart from "not synced
yet" (keeps waiting).

`enabled: false` still makes the whole chart a no-op, for a deliberate fresh
start.

## Manually triggering a backup for cert-restore

`templates/job.yaml` restores the `cert-manager`/`gateway` namespaces'
Secrets (TLS cert, ACME account key) from a Velero backup before
`gateway-config`'s ClusterIssuers/Gateway get created — so a cluster
rebuild finds a still-valid cert instead of triggering a fresh ACME order
(see `services/platform/gateway/config`'s own `values-scaleway.yaml`
`activeClusterIssuer` comment for why that matters — Let's Encrypt's rate
limit already bit us once, 2026-07-25).

The restore script only accepts a backup that is **labeled**
`velero.io/schedule-name=velero-cert-secrets` (see `templates/configmap.yaml`)
— this is what "a backup from the schedule" means, on purpose: it
guarantees the restored data actually came from the `velero-cert-secrets`
schedule (which backs up exactly `cert-manager`+`gateway`), not some
unrelated ad-hoc backup that happens to share a naming convention.

If you need a backup available *right now* — for a rebuild, without waiting
for the schedule's next `0 * * * *` tick — trigger one explicitly **from the
schedule**:

```bash
kubectl --context <ctx> exec -n velero deploy/velero -c velero -- \
  /velero backup create --from-schedule velero-cert-secrets --wait
```

**A plain `velero backup create <name>` (without `--from-schedule`) will NOT
work** — it does not get the `velero.io/schedule-name` label, so
`cert-restore` will never consider it eligible and will keep waiting
(confirmed live, 2026-07-29: pre-existing manual backups `manual-test-*` and
`velero-bucket-test-*` only carried `velero.io/storage-location`, no
`velero.io/schedule-name` — invisible to the restore script).

Verify a backup will actually be picked up:

```bash
kubectl --context <ctx> get backup -n velero -l velero.io/schedule-name=velero-cert-secrets
```
