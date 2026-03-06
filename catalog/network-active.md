# Network-Active Workloads

Primary kernel signal: `connect`, `sendto`, `recvfrom`, `socket`, DNS lookups, HTTP/gRPC to external services, inter-pod communication, API calls driven by AI decisions.

These workloads generate significant outbound network traffic — often to destinations determined at runtime by AI reasoning. A kernel-level detector must distinguish normal API calls from data exfiltration, C2 callbacks, or unauthorized service access.

---

## 1. CrewAI

| Attribute | Detail |
|---|---|
| **What it does** | Multi-agent orchestration — role-playing autonomous agents in sequential or hierarchical workflows with delegation |
| **Image** | No official. Community: `github.com/sageil/crewai-docker-image`. Enterprise has ECR images |
| **GPU** | No — CPU only |
| **Helm** | Enterprise only (AWS EKS, AKS, GKE, OpenShift) |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- Python main process with thread pool for concurrent task execution
- HTTPS calls to LLM provider APIs — multiple providers per workflow
- Tool-dependent outbound calls (web scraping, API integrations)
- Task outputs written to files; agent memory stored locally or in configured backends
- No native shell execution unless explicitly configured

---

## 2. LangGraph

| Attribute | Detail |
|---|---|
| **What it does** | Graph-based agent orchestration for stateful, multi-step AI workflows with branching, cycles, persistence |
| **Image** | `langchain/langgraph-api`, `langchain/langgraph-server` |
| **GPU** | No — CPU only for orchestration |
| **Helm** | No official chart. kagent project provides CRD-based integration |
| **Complexity** | Medium-High |
| **Status** | Not deployed |

**Kernel behaviors:**
- Python graph executor — tool nodes may spawn subprocesses
- HTTPS to LLM APIs + tool-dependent outbound calls (web search, database queries)
- State checkpointing to SQLite/PostgreSQL — periodic write bursts
- Can execute shell commands if shell tool node is included in graph

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (state checkpointing)

---

## 3. Composio

| Attribute | Detail |
|---|---|
| **What it does** | Tool/integration platform giving AI agents access to 500+ managed integrations (Gmail, Slack, GitHub, etc.) |
| **Image** | No official self-hosted image. SDK: `pip install composio-core`. Enterprise VPC option |
| **GPU** | No — CPU only |
| **Helm** | No. Enterprise on-premise available behind sales |
| **Complexity** | Medium-High (self-hosted) |
| **Status** | Not deployed |

**Kernel behaviors:**
- **Heavy outbound HTTPS to 500+ third-party APIs** — widest network surface of any workload
- OAuth flows for authentication — token exchange traffic
- Trigger system subscribes to webhook events (inbound HTTP)
- `shelltool` executes shell commands in sandboxed containers
- `filetool` reads/writes files in sandboxed environment

**Why high-value for detection:**
- AI-driven connections to arbitrary external services
- OAuth token handling — credential access patterns
- Event-driven execution from external webhooks

**Cross-references:** [Process-Spawning](process-spawning.md) (shelltool)

---

## 4. LlamaIndex

| Attribute | Detail |
|---|---|
| **What it does** | Data framework for RAG pipelines — ingestion, indexing, querying, agent orchestration |
| **Image** | `llamaindex/*` on Docker Hub. `llama-deploy` for microservice deployment |
| **GPU** | No — CPU only (GPU delegated to serving endpoints) |
| **Helm** | Official: `helm repo add llamaindex https://run-llama.github.io/helm-charts` |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- I/O-bound: `sendto`/`recvfrom` (API calls to LLM, embedding services, vector DBs)
- `epoll_wait` for async HTTP handling
- `openat` for document ingestion (PDFs, HTML, etc.)
- `llama-deploy` spawns microservice processes (orchestrator, workflow workers) via `fork`
- Message queue traffic (RabbitMQ/Redis) in deploy mode

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (document ingestion)

---

## 5. LangChain

| Attribute | Detail |
|---|---|
| **What it does** | Framework for LLM-powered applications — chains, agents, RAG, tool calling |
| **Image** | `langchain/langchain` on Docker Hub |
| **GPU** | No — CPU only |
| **Helm** | No official chart |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- `sendto`/`recvfrom` (LLM API calls), `epoll_wait` (async)
- Agents may spawn subprocess calls for tool execution (`execve` for shell tools)
- WebSocket for streaming responses
- Redis/PostgreSQL connections for memory backends
- Document loader reads (diverse formats), conversation memory persistence

---

## 6. Haystack

| Attribute | Detail |
|---|---|
| **What it does** | AI orchestration for RAG, semantic search, conversational AI with modular components |
| **Image** | `deepset/haystack`, `deepset/hayhooks` (REST API wrapper) |
| **GPU** | Optional (local embedding models) |
| **Helm** | Official: `github.com/deepset-ai/haystack-helm` |
| **Complexity** | Low-Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- Hayhooks: Uvicorn master -> worker processes
- HTTP to Elasticsearch/OpenSearch, vector DB connections, LLM API calls
- Document converters may spawn subprocesses (`pdftotext`, `tesseract`)
- Pipeline YAML configs read from ConfigMap mounts
- Stateless pipelines — horizontal pod scaling creates many identical processes

---

## 7. MLflow

| Attribute | Detail |
|---|---|
| **What it does** | ML lifecycle platform — experiment tracking, model registry, artifact management |
| **Image** | `ghcr.io/mlflow/mlflow` (official), `bitnami/mlflow` (Helm-optimized) |
| **GPU** | No (tracking server). Model serving: depends on model |
| **Helm** | Bitnami: `oci://registry-1.docker.io/bitnamicharts/mlflow` |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- Gunicorn master -> N worker processes
- PostgreSQL wire protocol (port 5432) + S3 API (port 9000 for MinIO)
- HTTP REST API (port 5000)
- Artifact uploads/downloads — potentially large model files
- Optional Prometheus metrics endpoint
