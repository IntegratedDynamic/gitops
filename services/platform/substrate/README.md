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

Settings kagent's agents need (chart values), each of them found by an error:

- `preview: [GoldenEgressPolicy, PerTemplateSnapshotLocation]` (API server, controller, atelet):
  without them the ActorTemplate kagent compiles is rejected (`Forbidden`). Preview features sit
  outside Substrate's compatibility policy.
- `atenetRouter.ingressAllowedSPIFFEIDs`: kagent's controller identity. Empty denies all ingress,
  and the router then closes every connection right after the TLS handshake, without logging why.
- `credentialProvider.namespacePolicies`: atespace `kagent` may have Secrets of the namespace `kagent`
  injected into outbound requests. Without it the egress proxy answers 403 to the model call.
