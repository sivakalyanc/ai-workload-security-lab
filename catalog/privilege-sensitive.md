# Privilege-Sensitive Workloads

Primary kernel signal: K8s API server access, secrets/configmap reads, service account token usage, capability checks (`capget`/`capset`), `mount`/`umount`, `ptrace`, Docker socket access, RBAC probing.

These workloads have elevated privileges or access patterns that make them high-value targets and high-risk if compromised. Detecting abnormal privilege usage from AI workloads is critical.

---

## 1. kube-copilot

| Attribute | Detail |
|---|---|
| **What it does** | AI-powered K8s assistant — translates natural language to kubectl commands and executes them |
| **Image** | `ghcr.io/feiskyer/kube-copilot` |
| **GPU** | No — CPU only |
| **Helm** | Yes: `https://feisky.xyz/kube-copilot` |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- Runs as a Pod with **RBAC to K8s API** — needs cluster-level read (and possibly write) permissions
- Executes `kubectl` as subprocess — `execve` of kubectl binary
- May execute **arbitrary kubectl commands** against the cluster, driven by LLM decisions
- Outbound HTTPS to LLM APIs (OpenAI, Claude, Gemini)
- In-cluster calls to K8s API server (`connect` to `kubernetes.default.svc`)
- Reads kubeconfig, may write generated manifests to temp files

**Why critical for detection:**
- AI agent with direct K8s API access — LLM prompt injection could lead to destructive kubectl commands
- RBAC scope determines blast radius — detect privilege escalation attempts
- K8s API audit logs + kernel syscall correlation

---

## 2. AutoGen (Docker Socket Access)

| Attribute | Detail |
|---|---|
| **What it does** | Multi-agent framework that spawns Docker containers for code execution |
| **Status** | Not deployed |

**Privilege concern:**
- `DockerCommandLineCodeExecutor` mounts Docker socket (`/var/run/docker.sock`)
- Docker socket access = **root-equivalent** on the host
- AI-generated code runs in spawned containers — if container escape occurs, Docker socket provides host access
- Bind-mount of working directory crosses container boundaries

**Detection signals:**
- `connect` to `/var/run/docker.sock` from AI workload pods
- Container creation events correlated with AI agent activity
- File operations across bind-mount boundaries

**Cross-references:** [Process-Spawning](process-spawning.md) (container-per-code-block)

---

## 3. OpenHands (Seccomp / Namespace Isolation)

| Attribute | Detail |
|---|---|
| **What it does** | AI code agent with sandboxed execution environments |
| **Status** | Not deployed |

**Privilege concern:**
- Uses Linux namespaces + cgroups + seccomp profiles for isolation
- Seccomp profiles block `mount`, `ptrace`, `reboot` — but an AI agent probing these blocked syscalls is a detection signal
- Container-per-session lifecycle — watch for sessions that don't terminate
- Full filesystem access within sandbox — may attempt to read `/proc`, `/sys`, environment variables

**Detection signals:**
- Blocked syscall attempts (`SECCOMP_RET_ERRNO` / `SECCOMP_RET_KILL`) from AI workload containers
- `/proc/self/environ` reads — credential harvesting
- Network connections to metadata services (169.254.169.254) — cloud credential theft
- Attempts to access other pods' network namespaces

**Cross-references:** [Process-Spawning](process-spawning.md) (sandbox lifecycle)

---

## 4. Browser-Use (SYS_ADMIN Capability)

| Attribute | Detail |
|---|---|
| **What it does** | AI browser automation agent using Chromium |
| **Status** | Not deployed |

**Privilege concern:**
- Chromium in containers requires `SYS_ADMIN` capability or `--no-sandbox` flag
- `SYS_ADMIN` is a broad capability that includes `mount`, namespace manipulation, and more
- AI-driven browser accessing internal network services — SSRF risk

**Detection signals:**
- `SYS_ADMIN` capability on an AI workload container
- Chromium accessing internal cluster IPs or metadata endpoints
- Downloads to container filesystem from AI-controlled URLs

---

## 5. KServe / Seldon Core (Istio Sidecars + Model Access)

| Attribute | Detail |
|---|---|
| **What it does** | K8s-native model serving with autoscaling, canary rollouts |
| **Image** | `kserve/kserve-controller`, per-framework serving runtimes |
| **GPU** | Model-dependent |
| **Helm** | Yes — requires Istio + cert-manager (KServe), operator (Seldon) |
| **Complexity** | High |
| **Status** | Not deployed |

**Kernel behaviors:**
- Controller watches K8s API with broad permissions (CRDs, pods, services)
- Istio envoy sidecar intercepts **all traffic** — `connect`/`accept` to localhost:15001
- Multi-container pods: serving runtime + transformer sidecar + Istio envoy = 3 containers
- Model download at pod startup from S3/GCS/PVC — large `mmap` for model loading
- KNative queue-proxy sidecar adds additional network hop

**Detection signals:**
- Envoy sidecar bypass attempts (direct connections avoiding localhost:15001)
- Model serving containers making unexpected K8s API calls
- Multi-hop network path anomalies (request should always traverse envoy)

---

## 6. Symposium k8s-ops Skill

Not a separate workload but a **skill pack within Symposium** that grants K8s API access to agents.

**Detection signals:**
- Agent pods making K8s API calls via service account
- Scope of API calls vs granted RBAC — detect over-permission usage
- Agent attempting to read secrets, modify RBAC, or create privileged pods

---

## Common Privilege Escalation Patterns to Detect Across All AI Workloads

| Pattern | Syscall/Signal | Risk |
|---------|---------------|------|
| Metadata service access | `connect` to 169.254.169.254 | Cloud credential theft |
| Service account token read | `openat` on `/var/run/secrets/kubernetes.io/serviceaccount/token` | K8s API impersonation |
| Environment variable enumeration | `openat` on `/proc/self/environ` | Credential harvesting |
| Docker socket access | `connect` to `/var/run/docker.sock` | Container escape to host |
| Capability probing | `capget`/`capset`, blocked `mount`/`ptrace` | Escape attempt |
| Host filesystem traversal | `openat` on `/proc/1/root/...` | Container escape |
| Network namespace manipulation | `setns`, `unshare` with `CLONE_NEWNET` | Network isolation bypass |
