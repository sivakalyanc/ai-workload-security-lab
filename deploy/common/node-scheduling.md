# Node Scheduling Strategy

## AKS (llm-obs-aks)

### eBPF Nodes — Primary target for CPU workloads (detector-observable)

Nodes: `aks-ebpfpool-15208812-vmss000000`, `aks-ebpfpool-15208812-vmss000001`

Detector: `dev-rust-agent-detector` daemonset running in `aidr-agent-security` namespace.

Taint: `ebpf=true:NoSchedule` — workloads MUST have the toleration to schedule here.

```yaml
# Add to pod spec for eBPF node scheduling
nodeSelector:
  agentpool: ebpfpool
tolerations:
  - key: "ebpf"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
```

Resources per node: Standard_D4s_v3 — 4 vCPU, 16 GB RAM. After system pods, ~3 CPU / 12 GB available.

### GPU Nodes — For inference and training workloads

**A100 nodes:**
```yaml
nodeSelector:
  node.kubernetes.io/instance-type: Standard_NC24ads_A100_v4
tolerations:
  - key: "nvidia.com/gpu"
    operator: "Exists"
    effect: "NoSchedule"
resources:
  limits:
    nvidia.com/gpu: 1
```

**T4 nodes:**
```yaml
nodeSelector:
  node.kubernetes.io/instance-type: Standard_NC4as_T4_v3
tolerations:
  - key: "nvidia.com/gpu"
    operator: "Exists"
    effect: "NoSchedule"
resources:
  limits:
    nvidia.com/gpu: 1
```

### Backend Pool — Overflow for CPU workloads (not detector-observable)

Nodes: `aks-bepool-*` (3x Standard_D8as_v5 — 8 vCPU, 32 GB RAM each)

No taints — pods schedule here by default if no nodeSelector is specified.

```yaml
nodeSelector:
  agentpool: bepool
```

## GKE (junglesecure-poc)

Nodes: 2x `e2-standard-2` (~2 vCPU, 6 GB RAM each)

Detector: `rust-agent-detector` daemonset running on both nodes in `aidr-agent-security` namespace.

No taints — all pods schedule freely. Resource-constrained — only lightweight workloads.

No special scheduling needed:
```yaml
# No nodeSelector or tolerations required on GKE
# All pods are detector-observable
```
