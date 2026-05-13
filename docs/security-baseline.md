# Security baseline

A walkthrough of every security control these manifests enable, what it costs, and what it actually buys you.

## Cluster-wide (assumed but not in this repo)

These belong on the cluster, not on a per-app basis:

- **API server only reachable via private endpoint or short authorized IP list** — see the [`aks-terraform-module`](https://github.com/shohrabniaz/aks-terraform-module) for that.
- **Azure AD authentication, local accounts disabled** — same module.
- **Azure Policy add-on** — Gatekeeper enforces policies cluster-wide; pair with [`azure-policy-aks-built-in`](https://learn.microsoft.com/azure/governance/policy/concepts/policy-for-kubernetes) initiative for a starting set.

## Per-namespace

### Pod Security Admission — `restricted`

`01-namespace-with-quotas.yaml` labels the namespace with `pod-security.kubernetes.io/enforce: restricted`. This rejects pods that:
- Run as root
- Mount the host filesystem / network
- Use host ports
- Run privileged containers
- Don't drop `ALL` capabilities

Cost: legacy apps that need a privileged init container won't run. Workaround: move them to a separate namespace with `baseline` (not `restricted`) policy and document why.

### ResourceQuota + LimitRange

Belt-and-braces against a runaway app or forgetful dev:
- ResourceQuota caps the whole namespace.
- LimitRange forces requests/limits onto pods that don't specify them.

Without LimitRange, a pod that forgets `resources:` will run with `BestEffort` QoS — first to be OOMKilled, never throttled, can starve neighbours.

## Per-workload

### Probes (`02-deployment-with-probes.yaml`)

Three distinct probes, three distinct jobs:
- **startup** — protects slow boots from being killed by liveness during initialisation
- **readiness** — controls Service endpoints (pulls pod out of LB rotation when unhealthy)
- **liveness** — controls whether kubelet restarts the container

**Common bug:** writing a liveness probe that calls a downstream dependency. When the downstream blips, all your pods get restarted, which makes everything worse. Liveness should be the cheapest "is this process alive and not deadlocked" check possible.

### `terminationGracePeriodSeconds: 60` + preStop sleep

When a pod is terminated:
1. kubelet sets pod status to `Terminating` and marks endpoint NotReady
2. **In parallel**, kubelet sends SIGTERM to container PID 1

The endpoint controller takes a few seconds to actually remove the pod from Services. Without `preStop sleep 15`, in-flight requests can arrive at a pod that's already started shutting down.

The 60s grace period is the budget for: 15s preStop + 30s longest expected request + 15s buffer.

### `readOnlyRootFilesystem: true`

Combined with explicit `emptyDir` mounts for `/tmp` and `/var/cache/webapp`. Stops a compromised process from writing arbitrary binaries to the container filesystem. Forces you to think about *where* state lives — usually a good thing.

### `automountServiceAccountToken: false`

Most workloads don't need to talk to the K8s API. Mounting the SA token by default leaks an attack surface for free. Opt back in only if the workload actually uses the K8s API.

### `securityContext.seccompProfile: RuntimeDefault`

Applies the container runtime's default seccomp profile. Blocks ~50 syscalls that no normal app needs. Worth doing — costs nothing, breaks almost nothing.

## NetworkPolicy: default deny

`05-network-policy.yaml` starts with a deny-all and adds three "allow" policies. This is the only correct way to do network segmentation — opt-in, not opt-out.

The egress policy explicitly excludes RFC1918 ranges and the AWS/Azure instance metadata service (`169.254.169.254`). An app that doesn't need to talk to the IMDS should not be able to. That's how SSRF turns into IAM credential theft otherwise.

## Secrets via External Secrets Operator

`07-external-secrets.yaml` pulls from Azure Key Vault using AKS Workload Identity. This means:
- Long-lived secrets live in Key Vault (auditable, rotateable).
- The app gets a K8s Secret it can mount as env vars or files.
- No Azure credential is ever copied to the cluster filesystem.
- Rotation is automatic on the `refreshInterval`.

Alternatives worth knowing:
- **Secrets Store CSI Driver + Key Vault Provider** — mounts secrets as files, no K8s Secret middleware. Lower blast radius if etcd leaks. More plumbing.
- **Sealed Secrets / SOPS** — secrets in Git, encrypted. Fine for GitOps, but rotation is a separate problem you have to solve.

## What this baseline does NOT cover

These are scoped out — they belong elsewhere:

- **Image signing / verification** (Cosign + admission policy) — supply-chain layer, part of the CI/CD repo
- **Runtime detection** (Falco / Defender for Containers) — cluster-wide tooling
- **Audit log shipping** — cluster config
- **CIS benchmark** runs — pre-prod compliance step

The pattern: this repo gets you to a sane *workload* baseline. Combine with the cluster module and a runtime detector for full coverage.
