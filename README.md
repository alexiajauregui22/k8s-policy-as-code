# Kubernetes Policy as Code

Kubernetes admission control, supply chain verification and zero-trust networking, fully tested in CI on an ephemeral kind cluster.

## Security layers
| Layer | Control | Tool |
|---|---|---|
| Pod configuration | Non-root, resource limits, no privilege escalation | Kyverno |
| Image origin | Trusted registry only, digest only (no mutable tags) | Kyverno |
| Supply chain | Only images with valid SLSA provenance from my CI pipeline (keyless, Sigstore + Rekor) | Kyverno + GitHub Artifact Attestations |
| Namespace baseline | Pod Security Admission `restricted` (defense in depth) | Kubernetes |
| Network | Default deny, only `role: frontend` can reach the app | NetworkPolicy |
| Compliance | NSA-CISA audit with a regression threshold | Kubescape |

## Pipeline tests
1. Insecure deployment (root, no limits, `nginx:latest`) → **blocked**
2. Hardened, signed deployment → **accepted and healthy**
3. Image without provenance from my own registry → **blocked**
4. Authorized client (`role: frontend`) → **reaches the app**
5. Unauthorized client → **times out**
6. Kubescape NSA-CISA score must stay **≥ 79%**

## Hardened workload
- `runAsNonRoot`, `runAsUser`/`runAsGroup` 10001
- `readOnlyRootFilesystem`, `capabilities: drop ALL`, `seccompProfile: RuntimeDefault`
- `automountServiceAccountToken: false`
- CPU/memory requests and limits
- Image pinned by digest
- `exec` health probes, compatible with default-deny networking

## Compliance results (NSA-CISA)
| | Initial | Final |
|---|---|---|
| Score | 75.96% | **79.81%** |
| Failed resources | 5 | **2** |
| Critical/High findings | 0 | **0** |

**Accepted risks:** 2 default cluster roles from kind (`cluster-admin`, `exec` permissions), restricted to platform administrators.
**Not evaluable in kind:** kubelet settings, etcd encryption and audit logs, which are evaluated on managed clusters (AKS/EKS/GKE).

## Lessons learned
- Admission webhooks may not be ready when their deployment is "Available": wait for readiness and retry.
- When deploying by digest, use the pipeline's deploy log as the source of truth (an attestation digest is not a runnable image).
- HTTP probes from the node can be blocked by default-deny policies; `exec` probes are not.
