# kagent (platform)

Wrapper around the vendor chart `kagent` 1.0.1 (OCI `ghcr.io/kagent-dev/kagent/helm`), plus the
PostgreSQL that kagent 1.x requires.

- `templates/postgres.yaml`: generated password (ESO Password generator, once), connection-string
  secret `kagent-postgres-auth`, a single-replica PostgreSQL StatefulSet and its init script
  (roles `kagent_owner`, `kagent_readwrite`, database `kagent`).
- Registered by infrastructure's `10-cluster/platform-apps/values-kagent.yaml` (not in this repo).

The agents themselves (`poc/kagent` in service-claude-worker) are a separate Application.

Known limits: one replica, no backup yet (Velero covers PVCs labelled for the schedule, check
before relying on it), passwords shared by the two roles (PoC simplification).
