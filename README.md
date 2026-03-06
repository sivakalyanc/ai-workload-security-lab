# AI Workload Security Lab

Test harness for exercising kernel-level AI security detection across GKE and AKS clusters.

## Purpose

Run diverse AI workloads — inference, agents, training, RAG pipelines — to generate varied kernel-level signals (syscalls, process trees, network patterns, filesystem access, GPU interactions) that a kernel-level security product must detect, fingerprint, and distinguish between normal and anomalous behavior.

## Workload Threat Surface Catalog

The catalog organizes all AI workloads by their **kernel-level behavior profile**, not by their ML function. This aligns with how a kernel-level detector sees them.

- [Catalog Overview + Infrastructure Inventory](catalog/README.md)
- [GPU Compute Workloads](catalog/gpu-compute.md) — CUDA/GPU memory, `ioctl`, NCCL, `/dev/nvidia*`
- [Process-Spawning Workloads](catalog/process-spawning.md) — `execve`, `fork`, `clone`, shell invocations, deep process trees
- [Network-Active Workloads](catalog/network-active.md) — `connect`, `sendto`, DNS, API calls, inter-pod comms
- [Filesystem-Intensive Workloads](catalog/filesystem-intensive.md) — `mmap`, large writes, checkpoints, model weight loading
- [Privilege-Sensitive Workloads](catalog/privilege-sensitive.md) — K8s API access, secrets, service account tokens, capabilities
- [Multi-Process Workloads](catalog/multi-process.md) — shared memory, worker pools, IPC, distributed coordination
- [Signal Coverage Matrix](catalog/signal-coverage-matrix.md) — Detection scenarios x workload mapping
