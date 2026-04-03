# GPU Configuration

## Requesting a GPU

```python
@app.function(gpu="A100")
def train():
    import torch
    assert torch.cuda.is_available()
```

## Available GPU Types

| GPU | VRAM | Max GPUs | Notes |
|-----|------|----------|-------|
| `T4` | 16 GB | 8 | Budget option |
| `L4` | 24 GB | 8 | Good value |
| `A10` | 24 GB | 4 | Mid-range (max 4 GPUs, 96 GB total) |
| `L40S` | 48 GB | 8 | **Recommended for inference** |
| `A100-40GB` | 40 GB | 8 | Training standard |
| `A100-80GB` | 80 GB | 8 | Large model training |
| `A100` | 40/80 GB | 8 | May auto-upgrade to 80 GB |
| `H100` | 80 GB | 8 | High-performance |
| `H100!` | 80 GB | 8 | Prevents auto-upgrade to H200 |
| `H200` | 141 GB | 8 | Maximum memory (HBM3e) |
| `B200` | Latest | 8 | Blackwell flagship |
| `B200+` | Latest | 8 | Allows upgrade to B300 |

## Multi-GPU

Append `:n` to request multiple GPUs on the same physical machine:

```python
@app.function(gpu="H100:8")   # 8x H100 = 640 GB VRAM
def train_large_model():
    ...

@app.function(gpu="A100:2")   # 2x A100
def train_medium_model():
    ...
```

**Notes:**
- All GPUs are on the same physical machine (no multi-node)
- Requesting >2 GPUs increases wait times
- Multi-node training is in private Beta

## GPU Fallbacks

Specify priority-ordered alternatives:

```python
@app.function(gpu=["H100", "A100-80GB", "A100-40GB:2"])
def flexible_training():
    # Modal tries H100 first, then A100-80GB, then 2x A100-40GB
    ...
```

## Automatic Upgrades

| Request | May Get | How to Prevent |
|---------|---------|---------------|
| `"A100"` | A100-80GB (free) | Use `"A100-40GB"` |
| `"H100"` | H200 (free) | Use `"H100!"` |
| `"B200+"` | B300 (free) | Use `"B200"` |

## GPU During Image Build

Some packages (e.g., `bitsandbytes`, Flash Attention) need GPU at install time:

```python
image = (
    modal.Image.debian_slim()
    .pip_install("flash-attn", gpu="H100")
)
```

## GPU Selection Guide

### Inference

| Model Size | Recommended GPU | Notes |
|-----------|----------------|-------|
| < 7B params | `T4` or `L4` | Budget-friendly |
| 7-13B params | `L40S` or `A100-40GB` | L40S is best value |
| 13-70B params | `A100-80GB` or `H100` | May need quantization on A100 |
| 70B+ params | `H100:2+` or `H200` | Multi-GPU required |

### Training

| Model Size | Recommended GPU | Notes |
|-----------|----------------|-------|
| < 7B LoRA | `A100-40GB` or `L40S` | Single GPU sufficient |
| 7-13B LoRA | `A100-80GB` or `H100` | |
| Full fine-tune 7B | `H100:2+` | Multi-GPU recommended |
| Full fine-tune 70B+ | `H100:8` or `H200:8` | Maximum resources |

### Cost Optimization

1. **Start with the cheapest GPU** that fits your VRAM needs
2. **Use GPU fallbacks** to maximize availability
3. **Use `L40S`** for inference — best cost/performance ratio
4. **Scale to zero** — don't pay for idle (`min_containers=0` is default)
5. **Batch requests** with `@modal.batched` to maximize GPU utilization

## PyTorch Multi-GPU Example

```python
@app.function(gpu="A100:2", timeout=7200)
def train_distributed():
    import subprocess
    import sys
    subprocess.run(
        ["torchrun", "--nproc_per_node=2", "train.py"],
        stdout=sys.stdout, stderr=sys.stderr, check=True
    )
```

For PyTorch Lightning, use `strategy="ddp_spawn"` or run as subprocess.

## Checking GPU in Container

```python
@app.function(gpu="A100")
def gpu_info():
    import torch
    print(f"Device: {torch.cuda.get_device_name(0)}")
    print(f"VRAM: {torch.cuda.get_device_properties(0).total_mem / 1e9:.1f} GB")
    print(f"CUDA: {torch.version.cuda}")
    print(f"Count: {torch.cuda.device_count()}")
```
