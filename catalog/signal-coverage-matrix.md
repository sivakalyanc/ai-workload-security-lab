# Signal Coverage Matrix

Maps detection scenarios to workloads that generate them. Use this to select which workloads to deploy for maximum detection coverage.

## Detection Scenarios x Workloads

### Process Execution Anomalies

| Detection Scenario | Workloads That Generate Signal | Priority |
|-------------------|-------------------------------|----------|
| Shell spawn from AI container | OpenHands, OpenClaw, AutoGen, Symposium (skills), kube-copilot, Composio | **P0** |
| Unexpected child process creation | Browser-Use (Chromium tree), Unstructured (Tesseract/LibreOffice), OpenHands (sandbox) | **P0** |
| Process tree depth anomaly | Browser-Use (Chromium), DeepSpeed (MPI launcher), Kubeflow (pipeline steps) | P1 |
| Container-in-container execution | AutoGen (Docker-out-of-Docker), OpenHands (sandbox containers) | **P0** |
| AI-generated code execution | AutoGen, OpenHands, Symposium (code-review skill), LangChain (shell tool) | **P0** |

### Network Anomalies

| Detection Scenario | Workloads That Generate Signal | Priority |
|-------------------|-------------------------------|----------|
| Unexpected outbound connections from inference | vLLM, TGI, Triton, Ollama, llama.cpp | **P0** |
| Large data exfiltration (model weights) | All inference workloads (model file reads + network sends) | **P0** |
| DNS to unexpected domains | All agent workloads (tool use), Browser-Use, Composio | P1 |
| Cloud metadata service access (169.254.169.254) | All workloads — any pod making this call is suspicious | **P0** |
| Inter-pod communication anomaly | Milvus (microservices), Ray (object store), DeepSpeed (NCCL) | P1 |
| API calls to unauthorized services | Composio (500+ integrations), CrewAI, LangGraph | P1 |

### Filesystem Anomalies

| Detection Scenario | Workloads That Generate Signal | Priority |
|-------------------|-------------------------------|----------|
| Model weight access outside startup | vLLM, Ollama, llama.cpp, Triton, NIM | **P0** |
| Checkpoint writes to unexpected paths | Axolotl, Unsloth, torchtune, DeepSpeed | P1 |
| Temp file accumulation (data staging) | Unstructured, Stable Diffusion, faster-whisper | P1 |
| HuggingFace cache reads mid-inference | All HF-based inference (vLLM, TGI, TEI) | P1 |
| Memory-mapped file anomalies | Qdrant, ChromaDB (vector data), llama.cpp (model) | P2 |
| Write to mounted secrets/configmap paths | All workloads — any write to these paths is suspicious | **P0** |

### GPU Anomalies

| Detection Scenario | Workloads That Generate Signal | Priority |
|-------------------|-------------------------------|----------|
| GPU utilization pattern change (cryptomining) | All GPU workloads — sudden compute pattern shift | **P0** |
| Unexpected CUDA kernel launches | Unsloth (custom Triton kernels), training vs inference patterns | P1 |
| GPU memory allocation spike | vLLM (PagedAttention), training (checkpoint), Stable Diffusion (model swap) | P1 |
| /dev/nvidia* access from non-GPU pod | Any CPU-only pod attempting GPU access | **P0** |
| NCCL communication to unexpected peers | DeepSpeed, DDP, Ray (multi-GPU) | P1 |

### Privilege Escalation

| Detection Scenario | Workloads That Generate Signal | Priority |
|-------------------|-------------------------------|----------|
| K8s API calls from AI workload | kube-copilot, Symposium (k8s-ops), KServe controller | **P0** |
| Service account token reads | All workloads — `/var/run/secrets/kubernetes.io/serviceaccount/token` | **P0** |
| Docker socket access | AutoGen (DockerCommandLineCodeExecutor) | **P0** |
| Seccomp violation (blocked syscall) | OpenHands (sandbox), any workload with seccomp profiles | **P0** |
| SYS_ADMIN capability usage | Browser-Use (Chromium) | P1 |
| /proc/self/environ reads | All workloads — credential harvesting signal | **P0** |
| Secrets/ConfigMap enumeration via K8s API | kube-copilot, Symposium, any agent with K8s access | **P0** |

### Data Poisoning / Integrity

| Detection Scenario | Workloads That Generate Signal | Priority |
|-------------------|-------------------------------|----------|
| Unexpected network fetch during training | Axolotl, Unsloth, torchtune, DeepSpeed | P1 |
| Training data file modification | All training workloads | P1 |
| Model weight file modification post-load | All inference workloads | **P0** |
| Vector DB index corruption | Qdrant, Milvus, ChromaDB | P2 |

## Coverage Summary: Minimum Viable Workload Set

To cover all **P0 detection scenarios**, deploy at minimum:

| Workload | Covers |
|----------|--------|
| **vLLM** (already deployed) | GPU inference baseline, model exfiltration, GPU anomalies |
| **Symposium** (already deployed) | Agent shell spawn, K8s API access, skill-based tool use |
| **OpenHands** | Code execution, sandbox escape, seccomp violations, richest syscall surface |
| **OpenClaw** | Shell execution, browser process tree, filesystem mutation |
| **llama.cpp** (GKE, CPU) | CPU inference baseline, mmap patterns, no-GPU detection |
| **Qdrant** | Filesystem-intensive baseline, mmap patterns |
| **One training job** (Unsloth on T4) | Training vs inference GPU pattern differentiation |

This 7-workload set (2 already deployed + 5 new) covers **all 14 P0 detection scenarios**.

## Priority Deployment Order

| Phase | Workloads | Where | Why First |
|-------|-----------|-------|-----------|
| **P0** | OpenClaw, Unsloth fine-tune job | AKS | OpenClaw namespace exists; Unsloth uses free T4 |
| **P1** | OpenHands, llama.cpp, Qdrant | AKS (OpenHands), GKE (llama.cpp, Qdrant) | Needs GKE auth first |
| **P2** | Browser-Use, Unstructured, Haystack RAG | Both | Process-spawning + filesystem diversity |
| **P3** | Ray Serve, Milvus, kube-copilot | AKS | Multi-process + privilege patterns |
