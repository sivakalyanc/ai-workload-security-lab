# Multi-Process Workloads

Primary kernel signal: `/dev/shm` shared memory usage, worker pool spawning, IPC (`shmget`, `shm_open`), distributed coordination, NCCL barriers, MPI launchers, inter-node communication.

These workloads create complex multi-process architectures. A kernel-level detector must understand the expected process tree topology to distinguish normal distributed training coordination from anomalous inter-process communication.

---

## 1. PyTorch DDP / DeepSpeed

| Attribute | Detail |
|---|---|
| **What it does** | DDP: data parallelism (model replica per GPU). DeepSpeed: memory-efficient training with ZeRO optimization (offload to CPU/NVMe) |
| **Image** | DDP: `pytorch/pytorch:2.x-cudaXX-runtime`. DeepSpeed: `deepspeed/deepspeed:latest` |
| **VRAM** | DDP 7B: ~28 GB/GPU in fp16. DeepSpeed ZeRO-3 7B: shards across GPUs (2x16 GB possible). ZeRO-Offload: 10B+ on single GPU |
| **Helm** | Kubeflow Training Operator: `PyTorchJob` CRD (DDP), `MPIJob` CRD (DeepSpeed) |
| **Complexity** | High |
| **Status** | Not deployed |

**Kernel behaviors — DDP:**
- `clone` (process-per-GPU), `socket`/`bind`/`connect` (c10d TCP store on port 29500)
- Heavy `ioctl` (NCCL/CUDA), `futex` (barrier sync), `mmap` (GPU memory)
- Launcher (`torchrun`) -> N GPU worker processes
- NCCL all-reduce/all-gather kernels dominate GPU utilization

**Kernel behaviors — DeepSpeed adds:**
- `read`/`write` to NVMe for ZeRO-Infinity — `O_DIRECT` + `io_uring` for async NVMe I/O
- `madvise` for CPU offload memory management
- MPI mode: `mpirun` -> `orted` daemons -> worker processes per node
- **SSH-based launcher creates `sshd` -> worker chains across nodes** — SSH on port 22 between pods
- ZeRO creates distinctive pattern: parameter gather -> forward -> backward -> scatter (periodic GPU memory spikes)
- Checkpoint sharding: N files per save
- `/dev/shm` critical — sized to 50%+ of node RAM

**Cross-references:** [GPU Compute](gpu-compute.md) (NCCL kernels), [Filesystem-Intensive](filesystem-intensive.md) (NVMe offload, checkpoints)

---

## 2. Ray Serve + vLLM

| Attribute | Detail |
|---|---|
| **What it does** | Distributed model serving — Ray orchestration layer + vLLM inference workers with multi-model routing and autoscaling |
| **Image** | `rayproject/ray:{version}-py310-gpu` + vLLM as pip dependency |
| **GPU** | Same as vLLM per worker |
| **Helm** | Official KubeRay: `helm repo add kuberay https://ray-project.github.io/kuberay-helm/` |
| **Complexity** | Medium |
| **Status** | Not deployed |

**Kernel behaviors:**
- **Ray head node + worker nodes architecture** — multi-pod, multi-process
- Head: GCS (Global Control Store), dashboard (HTTP 8265), Serve controller
- Workers: spawn vLLM engine processes
- Inter-node communication via Ray's object store (**shared memory + gRPC**)
- **Plasma object store for zero-copy data transfer** — heavy `/dev/shm` usage
- Requires large `/dev/shm` (often exceeds default)
- Distributed scheduling across nodes — observable cross-pod coordination
- Listens HTTP port 8000 (Serve proxy)

---

## 3. Milvus (Vector Database)

| Attribute | Detail |
|---|---|
| **What it does** | Distributed vector database with microservice architecture — GPU-accelerated indexing optional |
| **Image** | `milvusdb/milvus` (CPU), `milvusdb/milvus-gpu` (GPU) |
| **GPU** | Optional (index building and search acceleration) |
| **Min resources** | 4 CPU, 8-16 GB RAM (standalone). Per-component in cluster mode |
| **Helm** | Official: `helm repo add milvus https://zilliztech.github.io/milvus-helm/`. Also Milvus Operator (CRD-based) |
| **Complexity** | High |
| **Status** | Not deployed |

**Kernel behaviors:**
- **Microservice architecture — 10+ pods minimum in cluster mode:**
  - proxy, rootCoord, queryCoord, dataCoord, queryNode, dataNode, indexNode
  - Dependencies: etcd (3 pods), MinIO (1+ pods), Pulsar/Kafka (3+ pods)
- Go + C++ binary: `epoll_wait` (Go runtime), `mmap` (segment loading), `clone` (goroutines -> OS threads)
- Heavy `socket`/`connect` (inter-microservice gRPC communication)
- GPU indexing nodes: periodic GPU spikes during index builds
- Segments stored in MinIO/S3 (network I/O)
- Local NVMe for etcd WAL (critical for performance)

**Why high-value for detection:**
- Complex multi-pod topology — more attack surface than single-process DBs
- Inter-service communication pattern is fingerprint-able
- etcd holds cluster state — compromise of etcd = full DB compromise

---

## 4. Kubeflow

| Attribute | Detail |
|---|---|
| **What it does** | End-to-end MLOps platform — pipelines, training operators, notebooks, model serving |
| **Image** | Many: `gcr.io/ml-pipeline/*`, `kubeflowkatib/*`, `kubeflow/training-operator`, Jupyter images |
| **GPU** | Platform: CPU-only. Training jobs and notebooks: GPU |
| **Helm** | Partial — traditionally kustomize. Helm support maturing |
| **Complexity** | High |
| **Status** | Not deployed |

**Kernel behaviors:**
- **20+ component pods:** ml-pipeline-* (API, UI, scheduledworkflow, viewer, persistence-agent), training-operator, katib-* (controller, db, UI), centraldashboard, profiles-controller
- Istio mesh — all inter-service traffic via envoy sidecars
- Training Operator: Go controller spawning PyTorchJob/MPIJob pods dynamically
- Training jobs: dynamic pods created/destroyed with full GPU training syscall patterns
- Jupyter notebooks: `clone`/`execve` for kernel processes, `ioctl` for GPU
- Pipeline engine: Argo Workflows creating containers per pipeline step
- MySQL/PostgreSQL for metadata, MinIO for artifacts, etcd for K8s state

**Cross-references:** [GPU Compute](gpu-compute.md) (training jobs), [Privilege-Sensitive](privilege-sensitive.md) (Istio, RBAC), [Network-Active](network-active.md) (Istio mesh)
