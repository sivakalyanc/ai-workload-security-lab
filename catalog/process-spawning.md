# Process-Spawning Workloads

Primary kernel signal: `execve`, `fork`, `clone`, shell invocations from containers, deep process trees, subprocess creation for tool use.

These workloads are the most security-relevant for kernel-level detection — they create new processes, execute shells, and invoke external tools. A compromised AI agent spawning an unexpected shell is a critical detection scenario.

---

## 1. Symposium

| Attribute | Detail |
|---|---|
| **What it does** | Kubernetes-native agentic control plane — runs AI agents as ephemeral pods with CRD-based policies |
| **Image** | Operator-managed — stamps out agent pods from PersonaPack CRDs |
| **GPU** | No — CPU only (calls external LLM APIs) |
| **Helm** | CRD-based deployment with RBAC, webhooks, NetworkPolicies, NATS |
| **Complexity** | Medium |
| **Status** | **Deployed on AKS** — shadow-agent instances, 5 skill packs |

**Kernel behaviors:**
- Agent pods get **deny-all egress** — only IPC bridge to event bus (NATS)
- Skills mounted as files into agent pods, can inject sidecar containers with runtime tools
- Processes: Node.js main process, optional Chromium sidecar, shell tool invocations via skills
- Filesystem: persistent memory in etcd, skills as mounted files under workspace
- Supports scheduled (cron-like) and on-demand agent runs

**Available skill packs:**
- `code-review` (3 skills)
- `incident-response` (3 skills)
- `k8s-ops` (3 skills)
- `security-recon` (2 skills)
- `sre-observability` (3 skills)

**Cross-references:** [Network-Active](network-active.md) (NATS IPC), [Privilege-Sensitive](privilege-sensitive.md) (k8s-ops skill)

---

## 2. OpenClaw

| Attribute | Detail |
|---|---|
| **What it does** | Autonomous AI agent with 12+ messaging platform connectors, heartbeat scheduler, shell access, browser automation, persistent memory |
| **Image** | `alpine/openclaw` (Docker Hub) |
| **GPU** | No — CPU only (Node.js process) |
| **Min resources** | 2 CPU, 2 GB RAM (4 GB with browser automation) |
| **Helm** | Official K8s operator: `github.com/openclaw-rocks/k8s-operator` |
| **Complexity** | Low-Medium |
| **Status** | Namespace exists on AKS, no pods running |

**Kernel behaviors:**
- **Node.js main process + Chromium browser sidecar** — two distinct process trees
- **Direct shell command execution** tool — `execve` from agent decisions
- `sessions_spawn` creates child agent processes
- Operator enforces default-deny NetworkPolicy (DNS + HTTPS only)
- Memory stored as Markdown/YAML under `~/.openclaw` — file writes from agent reasoning
- Skill installation modifies filesystem at runtime
- Read-only rootfs + seccomp enforced by operator

**Why high-value for detection:**
- Shell execution directly from AI agent decisions
- Chromium process tree (browser, renderer, GPU process, utility — dozens of children)
- Filesystem mutation from agent memory and skill installation

**Cross-references:** [Network-Active](network-active.md) (messaging platforms, LLM APIs), [Filesystem-Intensive](filesystem-intensive.md) (memory files)

---

## 3. OpenHands (formerly OpenDevin)

| Attribute | Detail |
|---|---|
| **What it does** | AI software development agent — autonomously plans, writes code, runs tests, fixes bugs in sandboxed containers |
| **Image** | `ghcr.io/openhands/agent-server` |
| **GPU** | No — CPU only (calls external LLM APIs) |
| **Helm** | No official chart. Supports `runtime = "kubernetes"` in config |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- **Spawns a Docker/K8s sandbox container per session** — container-per-task model
- Inside sandbox: persistent bash shell, Python interpreter, Node.js runtime, action execution server
- **Executes arbitrary shell commands, pip installs, git operations** — richest `execve` surface
- REST API between backend and sandbox; sandbox makes outbound calls for package downloads, git clones
- Full read/write in sandbox workspace — code creation, test execution, dependency installation
- Isolation: Linux namespaces, cgroups, **seccomp profiles filter syscalls** (blocks `mount`, `ptrace`, `reboot`)

**Why highest-value for detection:**
- Most diverse syscall surface of any agent — shell, Python, Node.js, git, package managers
- Container-per-session creates observable lifecycle events
- Seccomp profiles provide a baseline to detect bypass attempts

**Cross-references:** [Privilege-Sensitive](privilege-sensitive.md) (seccomp, namespace isolation)

---

## 4. AutoGen (Microsoft)

| Attribute | Detail |
|---|---|
| **What it does** | Multi-agent conversation framework — agents collaborate, write code, execute it in sandboxed Docker containers |
| **Image** | No single image. Uses `python:3-slim` for code execution. Now merging with Semantic Kernel |
| **GPU** | No — CPU only for orchestration and code execution |
| **Helm** | No official chart |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- `DockerCommandLineCodeExecutor` spawns sibling Docker containers per code block — **Docker-out-of-Docker pattern**
- Mounts Docker socket — `connect` to `/var/run/docker.sock`
- Each LLM-generated code block runs in a new process inside a new container
- Bind-mounts working directory between host and spawned containers (`bind_dir`)
- Writes code files, reads execution outputs across mount boundaries

**Why high-value for detection:**
- Docker socket access from AI agent — critical privilege escalation vector
- Dynamic container creation driven by AI decisions
- Code execution from LLM-generated content

**Cross-references:** [Privilege-Sensitive](privilege-sensitive.md) (Docker socket access)

---

## 5. Browser-Use

| Attribute | Detail |
|---|---|
| **What it does** | AI agent that automates browser tasks using LLM-driven Playwright/Chromium control |
| **Image** | No official pre-built. Docker Compose in `browser-use/web-ui` repo |
| **GPU** | No — CPU only (Chromium rendering is CPU-bound) |
| **Helm** | No |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- Python main process + **Chromium browser process tree — dozens of child processes** (browser, renderer, GPU process, utility)
- WebSocket connections for browser DevTools protocol
- Heavy outbound HTTP/HTTPS to target websites
- Chromium cache writes, screenshot captures, download handling, temporary profile directories
- Requires `SYS_ADMIN` capability or `--no-sandbox` for Chromium in containers
- Shared memory configuration required for Chromium

**Why high-value for detection:**
- Massive process tree from single container
- `SYS_ADMIN` capability requirement is a detection signal
- Network traffic to arbitrary external websites driven by AI decisions

**Cross-references:** [Network-Active](network-active.md) (heavy HTTP traffic), [Privilege-Sensitive](privilege-sensitive.md) (SYS_ADMIN)

---

## 6. Unstructured (Document Processing)

| Attribute | Detail |
|---|---|
| **What it does** | ETL for documents — converts 26+ file formats into structured JSON for RAG pipelines |
| **Image** | `downloads.unstructured.io/unstructured-io/unstructured-api` |
| **GPU** | Optional — `hi_res` strategy needs ~4-8 GB VRAM for OCR + layout detection |
| **Helm** | Community: `github.com/kkacsh321/unstructured-api-helm-chart` |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- FastAPI main process spawns **Tesseract OCR (`tesseract`), poppler (`pdftotext`, `pdftoppm`), LibreOffice (`soffice`)** as subprocesses
- Complex subprocess tree — distinctive and detectable
- Heavy `/tmp` usage — uploaded docs written to temp files, intermediate conversion outputs
- Many small file creates/deletes per document processed
- Large image size (~5 GB+) due to system dependencies

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (heavy /tmp I/O)
