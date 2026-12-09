# kagent (platform)

Wrapper around the vendor chart `kagent` 1.0.1 (OCI `ghcr.io/kagent-dev/kagent/helm`), plus the
PostgreSQL that kagent 1.x requires.

- `templates/postgres.yaml`: generated password (ESO Password generator, once), connection-string
  secret `kagent-postgres-auth`, a single-replica PostgreSQL StatefulSet and its init script
  (roles `kagent_owner`, `kagent_readwrite`, database `kagent`).
- `templates/httproute.yaml` + the `sso-guard` subchart: the UI at `kagent.staging.scalepack.fr`,
  behind authentik's forward-auth. Only `platform-admins` (infrastructure `14-sso/managed`,
  application `kagent`): the UI can drive every agent.
- `templates/openrouter.yaml`: the model key. `kv/apps/kagent/openrouter` (OpenBao, declared in
  infrastructure `11-secrets/openbao/managed`, seeded by hand once like the Slack token) becomes the
  Secret `kagent-openrouter` through a namespaced SecretStore. The default model is
  `openrouter/auto` (OpenRouter picks the model per prompt), through the OpenAI-compatible provider.
- `templates/agent-hello.yaml`: a first agent without tools, to check the chain end to end.
  The Harness it runs on (`kagent-default`) comes from the vendor chart.
- Registered by infrastructure's `10-cluster/platform-apps/values-kagent.yaml` (not in this repo).

The agents themselves (`poc/kagent` in service-claude-worker) are a separate Application.

Known limits: one replica, no backup yet (Velero covers PVCs labelled for the schedule, check
before relying on it), passwords shared by the two roles (PoC simplification).

The agent's request to OpenRouter leaves through Substrate's egress proxy, which injects the key
from the Secret: that needs the credential provider grant in `../substrate` (see its README).
