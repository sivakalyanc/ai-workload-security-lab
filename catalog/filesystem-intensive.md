# Filesystem-Intensive Workloads

Primary kernel signal: `mmap`, `pread64`, `pwrite64`, `openat`, large sequential I/O, checkpoint saves, model weight loading, memory-mapped vector storage.

These workloads have distinctive file access patterns. A kernel-level detector can fingerprint normal model loading vs data exfiltration, and normal checkpoint saves vs unauthorized data writes.

---

## 1. Qdrant (Vector Database)

| Attribute | Detail |
|---|---|
| **What it does** | High-performance vector similarity search engine written in Rust |
| **Image** | `qdrant/qdrant` |
| **GPU** | Optional (GPU-accelerated search since v1.12) |
| **Min resources** | 0.5 CPU, 1 GB RAM. ~1.2 GB RAM per 1M vectors at 768d |
| **Helm** | Official: `helm repo add qdrant https://qdrant.github.io/qdrant-helm` |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- **Single multi-threaded Rust process — no child processes** (cleanest DB process tree)
- **`mmap` is the dominant I/O pattern** — memory-mapped vector storage files
- `madvise`/`munmap` for memory management of mapped regions
- `pread64`/`pwrite64` for index I/O
- `fallocate` for pre-allocating storage files
- Write-ahead log (WAL) sequential writes
- Segment merges create **periodic I/O bursts** — detectable pattern
- Requires local storage (NFS/S3 not supported)
- gRPC (port 6334) + REST (port 6333)

---

## 2. ChromaDB (Vector Database)

| Attribute | Detail |
|---|---|
| **What it does** | Lightweight embedding database with simple API |
| **Image** | `chromadb/chroma` |
| **GPU** | No |
| **Min resources** | 1 CPU, 2 GB RAM |
| **Helm** | Community: `helm repo add chroma https://amikos-tech.github.io/chromadb-chart/` |
| **Complexity** | Low |
| **Status** | Not deployed |

**Kernel behaviors:**
- **Single Rust process (v1.0+) — no child processes, no external dependencies** (cleanest process tree of all vector DBs)
- `mmap`/`pread64`/`pwrite64` for SQLite + HNSW index files
- `openat`/`close` for file descriptor management
- Persistent volume writes on index updates
- HTTP REST API on port 8000 only — simple network profile

---

## 3. Model Weight Loading Patterns (across all inference workloads)

Not a single workload but a **common filesystem pattern** across all inference/serving:

**Normal model loading signature:**
- Large sequential `mmap()` or `pread64()` of `.safetensors`, `.bin`, `.gguf` files at container startup
- Sizes: 2-140 GB depending on model
- Source: `/models`, `~/.cache/huggingface/`, `/opt/nim/.cache`, `~/.ollama/models/`
- Happens once at startup, then minimal disk I/O during inference

**Anomalous patterns to detect:**
- Model weight reads during inference (not startup) — possible exfiltration
- `sendto()` of large data blocks after model file reads
- Model files being written to unexpected paths
- New model downloads mid-operation (not at startup)

---

## 4. Training Checkpoint Patterns (across all training workloads)

**Normal checkpoint signature:**
- Periodic large sequential writes (`pwrite64`) — GB-scale per checkpoint
- Written to predictable paths (`/checkpoints/`, `/output/`, S3/blob storage)
- Frequency: every N steps or N minutes
- Optimizer state files can be multi-GB

**DeepSpeed-specific:**
- NVMe offload I/O: `O_DIRECT` + `io_uring`/`libaio` — async I/O to NVMe
- Checkpoint sharding: N files per save (one per GPU rank)

**Anomalous patterns to detect:**
- Checkpoint writes to unexpected paths (network mounts, /tmp)
- Checkpoint frequency changes mid-training
- Checkpoint files being read and sent over network (exfiltration)

---

## 5. Document Processing I/O (Unstructured, RAG pipelines)

**Normal pattern:**
- Heavy `/tmp` usage — uploaded documents written to temp files
- Intermediate conversion outputs (PDF -> images -> OCR text)
- Many small file creates/deletes per document
- Predictable file type transformations

**Anomalous patterns to detect:**
- Document content being written outside expected paths
- Temp files not being cleaned up (data persistence where expected ephemeral)
- Large file writes to network-accessible locations
