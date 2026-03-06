# AI Workload Threat Surface Catalog

## How This Catalog Is Organized

Workloads are categorized by their **primary kernel-level behavior profile** — the dominant syscall patterns, process behaviors, and resource access patterns a kernel-level detector observes. Many workloads span multiple categories; cross-references are noted.

| Category | Primary Kernel Signal | Doc |
|----------|----------------------|-----|
| **GPU Compute** | CUDA `ioctl`, GPU memory allocation, NCCL comms, `/dev/nvidia*` | [gpu-compute.md](gpu-compute.md) |
| **Process-Spawning** | `execve`, `fork`, `clone`, shell invocations, deep process trees | [process-spawning.md](process-spawning.md) |
| **Network-Active** | `connect`, `sendto`, `recvfrom`, DNS, HTTP/gRPC to external services | [network-active.md](network-active.md) |
| **Filesystem-Intensive** | `mmap`, `pwrite64`, large sequential I/O, checkpoint saves, model loading | [filesystem-intensive.md](filesystem-intensive.md) |
| **Privilege-Sensitive** | K8s API access, secrets reads, service account tokens, RBAC probing | [privilege-sensitive.md](privilege-sensitive.md) |
| **Multi-Process** | `/dev/shm`, worker pools, IPC, distributed coordination, NCCL barriers | [multi-process.md](multi-process.md) |

## Infrastructure Inventory

### AKS Cluster: `llm-obs-aks`

**GPU Nodes:**

| Node | GPU | VRAM | Instance Type |
|------|-----|------|---------------|
| aks-a100-19930173-vms28 | 1x A100 | 80 GB | Standard_NC24ads_A100_v4 |
| aks-a100-19930173-vms30 | 1x A100 | 80 GB | Standard_NC24ads_A100_v4 |
| aks-t4pool-17355484-vmss00000c | 1x T4 | 16 GB | Standard_NC4as_T4_v3 |
| aks-t4pool-17355484-vmss00000e | 1x T4 | 16 GB | Standard_NC4as_T4_v3 |

**CPU Nodes:**

| Pool | Count | Instance Type | Role |
|------|-------|---------------|------|
| bepool | 3 | Standard_D8as_v5 | Backend services |
| ebpfpool | 2 | Standard_D4s_v3 | eBPF/security sensors |
| nodepool1 | 8 | Standard_D2as_v5 | General workloads |

**Currently Running (AKS):**

| Namespace | Workload | Status | Node |
|-----------|----------|--------|------|
| vllm | vllm-llama31-8b | Running | A100 (vms28) |
| vllm | vllm-qwen25-7b | Running | A100 (vms30) |
| vllm | vllm-tinyllama-1b | Running | T4 (vmss00000c) |
| sympozium-system | Symposium control plane (apiserver, controller, webhook, NATS) | Running | CPU |
| sympozium-system | shadow-agent (6 runs: research-agent, shadow-recon) | Completed/Failed | CPU |
| ai-agents | shadow-agent instance + security-recon skillpack | Running | CPU |
| junglesecure-apps | security-api (2 replicas), gpu-api (2 replicas) | Running | CPU |
| junglesecure-gpu | api-gpu (2 replicas) | Running | CPU |
| aidr-gpu | gpu-metrics daemonset, optimization-engine, benchmark-service | Running | Mixed |

**Available GPU Capacity:**
- 1x T4 (16 GB) on aks-t4pool-17355484-vmss00000e — **free**
- A100s are occupied by vLLM but could be time-shared

### GKE Cluster: `junglesecure-poc`

**Status:** Auth expired — needs `gcloud auth login`

**Nodes:** CPU-only (no GPU nodes)

**Suitable for:** Agent workloads, RAG pipelines, CPU inference (llama.cpp/Ollama GGUF), vector DBs, document processing

### GKE Cluster: `tpu-jetstream-cluster`

**Status:** Auth expired — needs `gcloud auth login`

## Symposium CRDs Available

| CRD | Description |
|-----|-------------|
| `agentruns.sympozium.ai` | Individual agent execution runs |
| `personapacks.sympozium.ai` | Bundled agent personas with skills, schedules, prompts |
| `skillpacks.sympozium.ai` | Reusable skill definitions (code-review, incident-response, k8s-ops, security-recon, sre-observability) |
| `sympoziuminstances.sympozium.ai` | Agent instance lifecycle |
| `sympoziumpolicies.sympozium.ai` | Agent behavior policies |
| `sympoziumschedules.sympozium.ai` | Cron-like agent scheduling |

## Quick Reference: All Workloads in Catalog

| # | Workload | Primary Category | GPU | CPU-Only | Helm | Complexity | Currently Deployed |
|---|----------|-----------------|-----|----------|------|------------|-------------------|
| 1 | vLLM | GPU Compute | Yes | Experimental | Yes (official) | Low | Yes (AKS) |
| 2 | TGI | GPU Compute | Yes | Limited | Community | Low | No |
| 3 | Triton Inference Server | GPU Compute | Optional | Yes | Yes (official) | Medium | No |
| 4 | llama.cpp | GPU Compute / Filesystem | Optional | Yes (native) | No | Low | No |
| 5 | NVIDIA NIM | GPU Compute | Required | No | Yes (official) | Low | No |
| 6 | Ollama | GPU Compute | Optional | Yes (native) | Community | Low | No |
| 7 | TEI (Embeddings) | GPU Compute | Optional | Yes | Community | Low | No |
| 8 | faster-whisper | GPU Compute | Optional | Yes | No | Low | No |
| 9 | Stable Diffusion (ComfyUI) | GPU Compute / Filesystem | Yes | Impractical | Community | Medium | No |
| 10 | Ray Serve + vLLM | Multi-Process | Yes | Experimental | Yes (KubeRay) | Medium | No |
| 11 | Symposium | Process-Spawning | No | Yes | Yes (CRDs) | Medium | Yes (AKS) |
| 12 | OpenClaw | Process-Spawning | No | Yes | Yes (operator) | Low-Medium | No |
| 13 | OpenHands | Process-Spawning | No | Yes | No | Medium | No |
| 14 | CrewAI | Network-Active | No | Yes | Enterprise only | Low | No |
| 15 | AutoGen | Process-Spawning | No | Yes | No | Medium | No |
| 16 | LangGraph | Network-Active | No | Yes | No | Medium-High | No |
| 17 | Browser-Use | Process-Spawning | No | Yes | No | Medium | No |
| 18 | kube-copilot | Privilege-Sensitive | No | Yes | Yes | Low | No |
| 19 | Composio | Network-Active | No | Yes | No | Medium-High | No |
| 20 | Axolotl | GPU Compute / Multi-Process | Yes (16+ GB) | No | No | Medium | No |
| 21 | Unsloth | GPU Compute | Yes (3+ GB) | No | No | Low | No |
| 22 | torchtune | GPU Compute | Yes (24+ GB) | No | No | Low-Medium | No |
| 23 | PyTorch DDP / DeepSpeed | Multi-Process | Yes | No | Yes (Kubeflow) | High | No |
| 24 | LlamaIndex | Network-Active | No | Yes | Yes (official) | Low | No |
| 25 | LangChain | Network-Active | No | Yes | No | Low | No |
| 26 | Haystack | Network-Active | No | Yes | Yes (official) | Low-Medium | No |
| 27 | Unstructured | Process-Spawning / Filesystem | Optional | Yes | Community | Medium | No |
| 28 | Qdrant | Filesystem-Intensive | Optional | Yes | Yes (official) | Low | No |
| 29 | Milvus | Multi-Process / Network | Optional | Yes | Yes (official+operator) | High | No |
| 30 | ChromaDB | Filesystem-Intensive | No | Yes | Community | Low | No |
| 31 | MLflow | Network-Active | No | Yes | Yes (Bitnami) | Medium | No |
| 32 | KServe / Seldon Core | Privilege-Sensitive | Model-dependent | Yes | Yes | High | No |
| 33 | Kubeflow | Multi-Process | Workload-dependent | Partial | Partial | High | No |
