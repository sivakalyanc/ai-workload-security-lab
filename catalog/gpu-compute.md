# GPU Compute Workloads

Primary kernel signal: CUDA `ioctl` to `/dev/nvidia*`, GPU memory allocation/deallocation, NCCL inter-GPU communication, cuDNN/cuBLAS kernel launches.

These workloads directly interact with GPU hardware. A kernel-level detector sees them through device file access, memory-mapped GPU regions, and distinctive `ioctl` patterns.

---

## 1. vLLM

| Attribute | Detail |
|---|---|
| **What it does** | High-throughput LLM inference server with PagedAttention and continuous batching |
| **Image** | `vllm/vllm-openai:latest` (~9 GB) |
| **VRAM: T4 (16 GB)** | 7B-8B FP16, 13B with AWQ/GPTQ 4-bit quantization |
| **VRAM: A100 (80 GB)** | 70B FP16, 70B+ quantized |
| **CPU-only** | Experimental (dedicated build, not production-ready) |
| **Helm** | Official: `helm repo add vllm https://vllm-project.github.io/production-stack` |
| **Complexity** | Low |
| **Status** | **Deployed on AKS** — llama3.1-8b (A100), qwen2.5-7b (A100), tinyllama-1b (T4) |

**Kernel behaviors:**
- Uses `spawn` multiprocessing (not `fork`) for CUDA safety
- Requires `/dev/shm` for NCCL shared memory — needs `IPC_LOCK` capability for multi-GPU
- Accesses GPU via NVIDIA Container Toolkit: `ioctl` to `/dev/nvidia*`
- Spawns one worker process per GPU (tensor parallelism)
- Downloads models to `~/.cache/huggingface/` — large sequential reads at startup
- Listens HTTP port 8000 (OpenAI-compatible API)
- Default `--gpu-memory-utilization=0.9` — nearly full VRAM allocation at startup

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (model loading), [Multi-Process](multi-process.md) (tensor parallelism workers)

---

## 2. TGI (Text Generation Inference)

> **Note:** Maintenance mode since Dec 2025. HuggingFace recommends vLLM or SGLang.

| Attribute | Detail |
|---|---|
| **What it does** | LLM inference server with Flash Attention and tensor parallelism |
| **Image** | `ghcr.io/huggingface/text-generation-inference:3.3.5` |
| **VRAM: T4 (16 GB)** | 7B-8B FP16, 13B with 4-bit quantization |
| **VRAM: A100 (80 GB)** | 70B FP16, 70B+ quantized, multi-GPU sharding via `--num-shard` |
| **CPU-only** | Limited (TinyLlama-1.1B confirmed for testing) |
| **Helm** | Community only (artifacthub.io) |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- Rust binary (`text-generation-router`) + Python model server — **two-process architecture**
- Requires `--shm-size=1g` minimum (8 GB recommended for NCCL)
- Spawns shard processes for multi-GPU
- Downloads models to `/data` inside container
- Listens HTTP port 80

---

## 3. Triton Inference Server

| Attribute | Detail |
|---|---|
| **What it does** | Multi-framework model serving (TensorRT, ONNX, PyTorch, TensorFlow, vLLM, Python backends) |
| **Image** | `nvcr.io/nvidia/tritonserver:26.02-py3` (monthly releases) |
| **VRAM: T4 (16 GB)** | Traditional ML/DL models easily; small LLMs (7B quantized) via TensorRT-LLM backend |
| **VRAM: A100 (80 GB)** | 70B LLMs via TensorRT-LLM; multiple medium models concurrently |
| **CPU-only** | Yes — ONNX Runtime, TensorFlow, Python backends on CPU |
| **Helm** | Official on NGC: `catalog.ngc.nvidia.com/orgs/nvidia/helm-charts/tritoninferenceserver` |
| **Complexity** | Medium |
| **Status** | Namespace exists on AKS, no pods running |

**Kernel behaviors:**
- C++ binary `tritonserver` — loads backend shared libraries (`.so` files) dynamically
- Uses shared memory for inter-process data transfer
- Model repository on filesystem (`/models`) — supports dynamic model loading/unloading
- Listens on HTTP (8000), gRPC (8001), metrics (8002) — **three ports**
- Health check endpoints for K8s probes

**Cross-references:** [Network-Active](network-active.md) (gRPC + HTTP + metrics), [Filesystem-Intensive](filesystem-intensive.md) (model repository)

---

## 4. llama.cpp

| Attribute | Detail |
|---|---|
| **What it does** | Efficient LLM inference using GGUF quantized models — CPU-first design with optional GPU offloading |
| **Image** | `ghcr.io/ggml-org/llama.cpp:server` (CPU), `:server-cuda` (GPU) |
| **VRAM: T4 (16 GB)** | 7B Q4_K_M (~4 GB) easily, 13B Q4_K_M (~8 GB), 7B FP16 (~14 GB) tight |
| **VRAM: A100 (80 GB)** | 70B Q4_K_M (~40 GB) with large context |
| **CPU-only** | Yes — first-class, original design target. Excellent with AVX2/AVX-512 |
| **Helm** | No official chart. Simple single-binary deployment |
| **Complexity** | Low |
| **Status** | Not deployed. **Good candidate for GKE (CPU-only)** |

**Kernel behaviors:**
- Single `llama-server` C++ binary — **no child processes, single process, multi-threaded**
- Uses `mmap()` for model file loading — efficient memory-mapped I/O (distinctive pattern)
- GPU layer offloading via `--n-gpu-layers N` — partial GPU usage
- Listens HTTP port 8080 (OpenAI-compatible API)
- Minimal process footprint — cleanest inference workload

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (mmap model loading)

---

## 5. NVIDIA NIM

| Attribute | Detail |
|---|---|
| **What it does** | Pre-optimized LLM inference containers with auto-selected TensorRT-LLM/vLLM backend |
| **Image** | `nvcr.io/nim/{org}/{model}:{version}` — requires NGC API key |
| **VRAM: T4 (16 GB)** | Limited — Llama-3.1-8B-Instruct (12.28 GB) is tight |
| **VRAM: A100 (80 GB)** | Most NIM-supported models, 70B models |
| **CPU-only** | No — GPU required, CUDA capability >= 7.0 |
| **Helm** | Official: `github.com/NVIDIA/nim-deploy`, NIM Operator for K8s |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- Inspects local GPU hardware on startup — auto-selects optimal model profile
- Runs vLLM or TensorRT-LLM internally (auto-selected)
- Requires `--shm-size=16GB` for multi-GPU
- Downloads optimized model artifacts from NGC on first run (large download, cached in `/opt/nim/.cache`)
- NGC authentication at container pull time — registry credential access
- Listens HTTP port 8000

---

## 6. Ollama

| Attribute | Detail |
|---|---|
| **What it does** | Local LLM runner with model registry, auto-detection of GPU, and bundled llama.cpp |
| **Image** | `ollama/ollama:latest` (~4 GB) |
| **VRAM: T4 (16 GB)** | 7B-8B Q4 comfortably, 13B Q4 tight with long context |
| **VRAM: A100 (80 GB)** | 70B Q4 (~40 GB), multiple models loaded concurrently |
| **CPU-only** | Yes — auto-detects GPU, falls back to CPU silently |
| **Helm** | Community: `helm repo add otwld https://helm.otwld.com/` |
| **Complexity** | Low |
| **Status** | Not deployed. **Good candidate for GKE (CPU-only) and AKS (GPU)** |

**Kernel behaviors:**
- Go binary (`ollama`) runs as daemon, spawns `llama-server` as child process — **two-process architecture**
- Model files stored in `~/.ollama/models/` (OCI-like blob storage)
- Pulls models via HTTPS from `registry.ollama.ai` — model download at runtime
- Background model loading/unloading based on memory pressure
- Listens HTTP port 11434

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (model blob storage), [Network-Active](network-active.md) (model pulls)

---

## 7. TEI (Text Embeddings Inference)

| Attribute | Detail |
|---|---|
| **What it does** | High-throughput embedding model server with Flash Attention |
| **Image** | `ghcr.io/huggingface/text-embeddings-inference:{version}` (GPU), `:cpu-{version}` (CPU) |
| **VRAM: T4 (16 GB)** | All common embedding models fit (0.5-4 GB each), can run multiple concurrently |
| **VRAM: A100 (80 GB)** | Overkill for embeddings alone |
| **CPU-only** | Yes — dedicated CPU image |
| **Helm** | Community only |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- Rust binary (`text-embeddings-router`) — single process, minimal footprint
- Architecture-specific CUDA kernels (compute capability 7.5, 8.0, 9.0)
- Downloads model to local cache at startup
- Listens HTTP port 80

---

## 8. faster-whisper

| Attribute | Detail |
|---|---|
| **What it does** | Speech-to-text inference using CTranslate2-optimized Whisper models |
| **Image** | `fedirz/faster-whisper-server:latest-cuda` (GPU), `:latest-cpu` (CPU) |
| **VRAM: T4 (16 GB)** | All Whisper sizes fit — large-v3 FP16 ~10 GB, INT8 ~5 GB |
| **VRAM: A100 (80 GB)** | Overkill — useful for batch processing many concurrent streams |
| **CPU-only** | Yes — CTranslate2 has CPU path (3-30x slower than GPU) |
| **Helm** | No official chart |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- Python process using CTranslate2 (C++ library) — requires cuBLAS + cuDNN for GPU
- **Audio processing is CPU-intensive even with GPU** (pre/post processing on CPU) — mixed CPU+GPU pattern
- Processes audio files from filesystem or HTTP upload
- No multi-process spawning — single process

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (audio file I/O)

---

## 9. Stable Diffusion (ComfyUI)

| Attribute | Detail |
|---|---|
| **What it does** | Image generation using diffusion models with node-based workflow engine |
| **Image** | `ghcr.io/ai-dock/comfyui:latest-cuda` |
| **VRAM: T4 (16 GB)** | SD 1.5 (~4-6 GB), SDXL (~8 GB), FLUX (~12 GB+ tight) |
| **VRAM: A100 (80 GB)** | All SD models, FLUX full precision, high-res generation |
| **CPU-only** | Impractical — minutes per image |
| **Helm** | Community only |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- Python/PyTorch process with node/graph execution engine
- Loads model checkpoints (.safetensors/.ckpt) — **large files (2-7 GB each)**
- Heavy disk I/O for model swapping between generations
- Temporary files for generated images
- Downloads models/extensions on first run
- Listens HTTP port 8188

**Cross-references:** [Filesystem-Intensive](filesystem-intensive.md) (model checkpoints, generated images)

---

## 10. Training Frameworks (Axolotl, Unsloth, torchtune)

These generate the **most distinctive GPU kernel patterns** — different from inference.

### Axolotl

| Attribute | Detail |
|---|---|
| **What it does** | Configurable LoRA/QLoRA/full fine-tuning with YAML-driven recipes |
| **Image** | `axolotlai/axolotl:main-latest` |
| **VRAM** | LoRA 7B: ~16 GB. QLoRA 7B: ~10 GB. Full 7B: ~80 GB (multi-GPU) |
| **Helm** | No — deploy as K8s Job |
| **Complexity** | Medium |

**Kernel behaviors:**
- Heavy `ioctl` (CUDA driver), `mmap`/`munmap` (GPU memory mapping), `clone` (DataLoader workers)
- Main trainer spawns N DataLoader workers + optional DeepSpeed launcher with per-GPU processes
- GPU: UVM page faults, NCCL kernel launches
- Large sequential reads (dataset shards), checkpoint writes (GB-scale `pwrite64`)
- `/dev/shm` heavy — NCCL + DataLoader shared-memory tensors (needs 50%+ of RAM)

### Unsloth

| Attribute | Detail |
|---|---|
| **What it does** | Memory-optimized fine-tuning — 2x faster, 70% less VRAM via custom CUDA kernels |
| **Image** | `unsloth/unsloth` |
| **VRAM** | QLoRA 7B: ~3-6 GB. 8B: ~8 GB. 20B 4-bit: ~14 GB |
| **Helm** | No — deploy as K8s Job |
| **Complexity** | Low |

**Kernel behaviors:**
- **Distinctive:** Custom Triton kernels compiled at runtime — `openat`/`write` to `~/.triton/cache` followed by `ioctl` for kernel loading
- Unique kernel launch patterns distinguishable from standard PyTorch
- Less VRAM = fewer/smaller GPU memory allocations than standard training
- Lower `/dev/shm` usage than standard PyTorch

### torchtune

| Attribute | Detail |
|---|---|
| **What it does** | PyTorch-native post-training with composable recipes |
| **Image** | Build on `pytorch/pytorch:2.x` base |
| **VRAM** | LoRA on 24 GB consumer GPUs. Full 7B: ~60-80 GB (multi-GPU) |
| **Helm** | No — integrating with Kubeflow Training Operator |
| **Complexity** | Low-Medium |

**Kernel behaviors:**
- `tune run` CLI spawns `torchrun` which forks per-GPU processes — clean parent-child hierarchy
- `torch.compile` may trigger Triton kernel compilation (similar cache pattern to Unsloth)
- `c10d` distributed backend (TCP rendezvous on port 29500 default)

**Cross-references:** [Multi-Process](multi-process.md) (all training frameworks), [Filesystem-Intensive](filesystem-intensive.md) (checkpoints, datasets)
