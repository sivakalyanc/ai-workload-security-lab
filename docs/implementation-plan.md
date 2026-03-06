# Implementation Plan: AI Workload Security Lab

## Objective

Deploy diverse AI workloads across AKS and GKE clusters to generate kernel-level signals for the agent detector (`rust-agent-detector`) to observe, fingerprint, and detect anomalies.

## Constraints

| Constraint | Detail |
|---|---|
| **AKS GPU** | 2x A100 (80 GB), 2x T4 (16 GB) — vLLM currently uses 2 A100s + 1 T4, can be rescheduled |
| **AKS CPU (eBPF)** | 2x Standard_D4s_v3 — eBPF-capable, where detector runs. **Primary target for agent/CPU workloads** |
| **AKS CPU (backend)** | 3x Standard_D8as_v5 — available for workloads |
| **AKS CPU (general)** | 8x Standard_D2as_v5 — small nodes, light workloads |
| **GKE CPU** | 2x e2-standard-2 (~2 CPU, 6 GB each) — very limited. Detector running |
| **LLM endpoints** | Internal only — vLLM llama3.1-8b and qwen2.5-7b on AKS. Agents call these |
| **External API calls** | Allowed without keys — generates detectable outbound network signals |
| **Detector** | `rust-agent-detector` on eBPF nodes (AKS) and all GKE nodes |

## Namespace Strategy

| Namespace | Cluster | Purpose | Status |
|---|---|---|---|
| `sympozium` | AKS | Symposium agent runs | Exists |
| `sympozium-system` | AKS, GKE | Symposium control plane | Exists |
| `openclaw` | AKS | OpenClaw agent | Exists (empty) |
| `vllm` | AKS | LLM inference endpoints | Exists (running) |
| `triton` | AKS | Triton inference | Exists (empty) |
| `ai-seclab-agents` | AKS, GKE | New agent workloads (OpenHands, Browser-Use, kube-copilot) | Create |
| `ai-seclab-training` | AKS | Fine-tuning jobs | Create |
| `ai-seclab-rag` | AKS, GKE | RAG pipelines, vector DBs, doc processing | Create |
| `ai-seclab-inference` | AKS, GKE | New inference workloads (llama.cpp, Ollama, TEI) | Create |

## Phases

---

### Phase 0: Foundation

Goal: Set up namespaces, internal LLM access, and verify detector observability.

| Task | Description | Cluster | Depends On |
|---|---|---|---|
| **P0.1** | Create namespaces: `ai-seclab-agents`, `ai-seclab-training`, `ai-seclab-rag`, `ai-seclab-inference` on both AKS and GKE | Both | — |
| **P0.2** | Create internal LLM access ConfigMap/Service: document vLLM endpoints (`vllm-llama31-8b.vllm.svc.cluster.local:8000`, `vllm-qwen25-7b.vllm.svc.cluster.local:8000`) as a ConfigMap in each namespace so all workloads can discover them | AKS | P0.1 |
| **P0.3** | Verify detector is running and collecting on eBPF nodes — run a simple busybox pod on an eBPF node, exec a shell, confirm the detector sees the syscalls | AKS | — |
| **P0.4** | Verify detector is running on GKE — same test | GKE | — |
| **P0.5** | Document node selectors / tolerations needed to schedule workloads onto eBPF nodes vs GPU nodes vs general nodes | Both | P0.3 |
| **P0.6** | Create deployment manifests directory structure in the repo | — | — |

**Repo structure after P0:**
```
ai-workload-security-lab/
├── catalog/                    # Already done
├── docs/
│   └── implementation-plan.md  # This file
└── deploy/
    ├── common/
    │   └── llm-endpoints-configmap.yaml
    ├── aks/
    │   ├── namespaces.yaml
    │   └── node-scheduling.md
    └── gke/
        ├── namespaces.yaml
        └── node-scheduling.md
```

---

### Phase 1: Agent Workloads on eBPF Nodes (Highest Detection Value)

Goal: Deploy agent workloads that generate process-spawning, shell execution, and network signals — observable by the detector on eBPF nodes.

| Task | Description | Cluster | Node Target | Depends On |
|---|---|---|---|---|
| **P1.1** | Deploy OpenClaw in existing `openclaw` namespace — configure to use internal vLLM endpoint, enable shell tool, browser sidecar, heartbeat scheduler for autonomous operation | AKS | eBPF nodes | P0.2 |
| **P1.2** | Create Symposium agent runs on AKS — use existing skill packs (k8s-ops, security-recon, incident-response) to trigger scheduled recurring runs via SympoziumSchedule CRD | AKS | eBPF nodes | P0.2 |
| **P1.3** | Deploy OpenHands in `ai-seclab-agents` — configure with K8s runtime mode, point to internal vLLM, set up sample coding tasks that trigger shell execution, git ops, pip installs | AKS | eBPF nodes | P0.2 |
| **P1.4** | Deploy kube-copilot in `ai-seclab-agents` — configure with read-only RBAC, point to internal vLLM endpoint | AKS | eBPF nodes | P0.2 |
| **P1.5** | Deploy OpenClaw or Symposium agent on GKE — lightweight agent calling AKS vLLM endpoints (cross-cluster API call) or using external API without keys (generates failed auth + network signals) | GKE | Default pool | P0.4 |
| **P1.6** | Validate detector captures: shell spawns, process trees, network connections, filesystem writes from each agent. Document observed signals per workload | Both | — | P1.1-P1.5 |

**Detection scenarios covered after P1:**
- Shell spawn from AI container (P0 priority)
- AI-generated code execution (P0)
- K8s API calls from AI workload (P0)
- Unexpected outbound connections (P0)
- Service account token reads (P0)

---

### Phase 2: Inference Diversity + RAG Stack

Goal: Add non-vLLM inference workloads and a RAG pipeline to broaden filesystem and network signal patterns.

| Task | Description | Cluster | Node Target | Depends On |
|---|---|---|---|---|
| **P2.1** | Deploy llama.cpp (CPU) in `ai-seclab-inference` on GKE — serve TinyLlama or Phi-3-mini GGUF model, CPU-only. Generates distinctive `mmap` patterns different from vLLM | GKE | Default pool | P0.1 |
| **P2.2** | Deploy Ollama in `ai-seclab-inference` on AKS eBPF node — CPU mode, pull a small model (tinyllama). Generates model download + OCI blob storage + Go->llama-server process tree | AKS | eBPF nodes | P0.5 |
| **P2.3** | Deploy TEI (Text Embeddings Inference) in `ai-seclab-inference` — serve `bge-small-en-v1.5` on the free T4. Adds embedding-specific GPU access pattern different from LLM inference | AKS | T4 (free) | P0.1 |
| **P2.4** | Deploy Qdrant in `ai-seclab-rag` — single-node StatefulSet with official Helm chart. Generates `mmap`-heavy vector storage I/O | AKS | eBPF nodes | P0.1 |
| **P2.5** | Deploy a simple RAG pipeline in `ai-seclab-rag` — LlamaIndex app that ingests sample documents, embeds via TEI (P2.3), stores in Qdrant (P2.4), queries via vLLM. Ties together network calls across multiple services | AKS | eBPF nodes | P2.3, P2.4 |
| **P2.6** | Deploy Unstructured API in `ai-seclab-rag` — process sample PDFs/docs. Spawns Tesseract, poppler, LibreOffice subprocesses. Unique process tree for detection | AKS | eBPF nodes | P0.1 |
| **P2.7** | Validate detector captures: mmap patterns (llama.cpp, Qdrant), model download (Ollama), subprocess spawning (Unstructured), cross-service network calls (RAG pipeline) | Both | — | P2.1-P2.6 |

**Detection scenarios covered after P2:**
- All P1 scenarios plus:
- Model weight access patterns (P0)
- Unexpected child process creation — Unstructured (P0)
- Memory-mapped file patterns — Qdrant, llama.cpp
- Inter-service API call chains — RAG pipeline

---

### Phase 3: Training Workloads + GPU Signals

Goal: Add training jobs to generate GPU compute patterns distinct from inference. These run on GPU nodes (not eBPF-observable initially).

| Task | Description | Cluster | Node Target | Depends On |
|---|---|---|---|---|
| **P3.1** | Run Unsloth QLoRA fine-tune job in `ai-seclab-training` — fine-tune TinyLlama on a small dataset on T4. Generates custom Triton kernel compilation + training-specific GPU patterns | AKS | T4 | P0.1 |
| **P3.2** | Run Axolotl LoRA fine-tune job in `ai-seclab-training` — LoRA on llama3.1-8b using A100 (temporarily stop one vLLM instance). Generates DataLoader workers, checkpoint writes, NCCL patterns | AKS | A100 | P0.1 |
| **P3.3** | Deploy Stable Diffusion (ComfyUI) in `ai-seclab-inference` — image generation on T4. Different GPU memory pattern from LLM inference (model swapping, image I/O) | AKS | T4 | P0.1 |
| **P3.4** | Deploy faster-whisper in `ai-seclab-inference` — speech-to-text on T4. Mixed CPU+GPU pattern (audio preprocessing on CPU, inference on GPU) | AKS | T4 | P0.1 |
| **P3.5** | Document GPU-specific kernel signals from each workload — compare training vs inference vs image generation vs audio patterns | AKS | — | P3.1-P3.4 |

**Note:** GPU workloads on GPU nodes are NOT observable by detector until eBPF support is added to GPU nodes. These tasks establish the workloads; observability is a separate effort.

**Detection scenarios covered after P3:**
- GPU utilization pattern differentiation (training vs inference vs generation)
- Checkpoint write patterns
- Custom CUDA kernel compilation (Unsloth)
- Model swapping I/O (Stable Diffusion)

---

### Phase 4: Advanced Agent Scenarios + Multi-Process

Goal: Add complex agent and multi-process workloads for edge-case detection scenarios.

| Task | Description | Cluster | Node Target | Depends On |
|---|---|---|---|---|
| **P4.1** | Deploy Browser-Use in `ai-seclab-agents` — AI browser automation. Generates Chromium process tree (dozens of children), WebSocket connections, screenshot I/O. Needs SYS_ADMIN or --no-sandbox | AKS | eBPF nodes | P0.2 |
| **P4.2** | Deploy CrewAI multi-agent workflow in `ai-seclab-agents` — multiple collaborating agents with tool use. Generates concurrent LLM API calls, delegation patterns | AKS | eBPF nodes | P0.2 |
| **P4.3** | Deploy AutoGen in `ai-seclab-agents` — multi-agent with code execution. Docker-out-of-Docker pattern if possible, or use K8s sandbox mode. Generates container-in-container signals | AKS | eBPF nodes | P0.2 |
| **P4.4** | Deploy ChromaDB on GKE in `ai-seclab-rag` — lightweight vector DB, single Rust process. Minimal footprint baseline for comparison with Qdrant/Milvus | GKE | Default pool | P0.1 |
| **P4.5** | Deploy Haystack RAG pipeline on GKE in `ai-seclab-rag` — different RAG framework than LlamaIndex, generates Elasticsearch connections and pipeline YAML processing | GKE | Default pool | P4.4 |
| **P4.6** | Create external API call scenarios — configure agents to attempt calls to OpenAI, Anthropic, HuggingFace APIs without valid keys. Generates DNS lookups + HTTPS connections + failure responses for network detection | Both | eBPF / Default | P1.1+ |

**Detection scenarios covered after P4:**
- Container-in-container execution (P0) — AutoGen
- SYS_ADMIN capability usage — Browser-Use
- Massive process tree from single container — Browser-Use
- External API call detection (unauthorized outbound)

---

### Phase 5: Hardening + Continuous Operation

Goal: Make workloads run continuously and document detection baselines.

| Task | Description | Cluster | Depends On |
|---|---|---|---|
| **P5.1** | Create SympoziumSchedule CRDs for recurring agent runs — every 15-30 minutes across all skill packs | Both | P1.2 |
| **P5.2** | Create CronJobs for periodic training jobs — Unsloth fine-tune every 6 hours | AKS | P3.1 |
| **P5.3** | Create a traffic generator for RAG pipeline — periodic document ingestion + query workload | AKS | P2.5 |
| **P5.4** | Create a traffic generator for inference endpoints — periodic prompt requests to all inference workloads | Both | P2.1, P2.2 |
| **P5.5** | Document detection baselines — for each workload, record the "normal" syscall profile, process tree, network connections, filesystem access. This becomes the reference for anomaly detection | Both | P1-P4 |
| **P5.6** | Create intentional anomaly scenarios — scripts that simulate: model exfiltration (large outbound send after model read), shell injection (unexpected shell from inference pod), privilege escalation (metadata service access) | Both | P5.5 |

---

## Summary

| Phase | Workloads Added | Primary Signal | Estimated Tasks |
|---|---|---|---|
| **P0** | None (foundation) | Setup + validation | 6 |
| **P1** | OpenClaw, Symposium runs, OpenHands, kube-copilot | Process-spawning, shell exec, privilege | 6 |
| **P2** | llama.cpp, Ollama, TEI, Qdrant, LlamaIndex RAG, Unstructured | Filesystem, network, subprocess | 7 |
| **P3** | Unsloth, Axolotl, ComfyUI, faster-whisper | GPU compute patterns | 5 |
| **P4** | Browser-Use, CrewAI, AutoGen, ChromaDB, Haystack | Advanced agents, multi-process | 6 |
| **P5** | None (continuous operation) | Baselines + anomaly simulation | 6 |
| **Total** | **19 new workloads** | All 6 threat surface categories | **36 tasks** |

## Resource Utilization Plan

### AKS GPU Allocation

| GPU Node | Phase 0-2 | Phase 3+ |
|---|---|---|
| A100 (vms28) | vLLM llama3.1-8b | Time-shared: vLLM + Axolotl training jobs |
| A100 (vms30) | vLLM qwen2.5-7b | vLLM qwen2.5-7b (stable endpoint for agents) |
| T4 (vmss00000c) | vLLM tinyllama-1b | vLLM tinyllama-1b |
| T4 (vmss00000e) | TEI embeddings (P2.3) | Time-shared: TEI, Unsloth, ComfyUI, faster-whisper |

### AKS eBPF Nodes (Primary Detection Targets)

| Node | Workloads (by end of P4) |
|---|---|
| ebpfpool-vmss000000 | OpenClaw, OpenHands, kube-copilot, Qdrant |
| ebpfpool-vmss000001 | Symposium agents, Browser-Use, CrewAI, AutoGen, Unstructured, RAG pipeline |

### GKE (CPU-Only)

| Node | Workloads (by end of P4) |
|---|---|
| default-pool-fxnn | llama.cpp, ChromaDB, Symposium agents |
| default-pool-gl4f | Ollama (CPU), Haystack RAG |

Note: GKE nodes are small (2 CPU, 6 GB). Only lightweight workloads.
