# substrate

[Agent Substrate](https://github.com/agent-substrate/substrate), the sandboxed
actor runtime kagent 1.x runs agents on. kagent's build (`kagent-dev/substrate`,
v1.0.0), because kagent 1.0.1 pins it.

Needs Kubernetes 1.37+ (Pod Certificates, ClusterTrustBundle).

Charts, in deployment order (infrastructure `platform-apps/values-kagent.yaml`):

| Chart | What |
|---|---|
| `prereqs` | CA/JWT pools and API authentication config (upstream's `ate-setup`, as a Job), PostgreSQL, snapshot store credentials |
| `crds`, `podcert` | CRDs; the Pod Certificate signers |
| `atelet` | the node DaemonSet |
| `chart` | control plane, router, egress, bundled RustFS |

Known limits (proof of concept): CA pools are recreated with each cluster;
snapshots sit on RustFS's small in-cluster volume with its default credentials;
PostgreSQL is a single replica without backup.
