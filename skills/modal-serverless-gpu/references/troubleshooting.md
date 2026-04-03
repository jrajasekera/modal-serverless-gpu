# Troubleshooting

## Common Errors

### CUDA Initialization Failure

**Error:** `CUDA driver version is insufficient` or `cuInit failed`

**Fixes:**
- Ensure your image has CUDA-compatible packages: `pip_install("torch", gpu="H100")`
- For L4 GPUs: retry `cuInit` if first attempt fails (known issue)
- Verify you're requesting a GPU: `@app.function(gpu="A100")`

### Out of Memory (OOM)

**Error:** `CUDA out of memory` or container killed

**Fixes:**
1. Request a GPU with more VRAM (e.g., `A100-80GB` instead of `A100-40GB`)
2. Increase `memory` parameter for CPU OOM: `@app.function(memory=65536)`
3. Use memory limits to get hard OOM kills instead of swap: `memory=(8192, 16384)`
4. Reduce batch size or model precision
5. Enable gradient checkpointing for training workloads

### Function Timeout

**Error:** `FunctionTimeoutError`

**Fix:** Increase timeout (default is 300 seconds, max 86400):
```python
@app.function(timeout=3600)  # 1 hour
def long_running():
    ...
```

### 413 Content Too Large

**Error:** gRPC payload limit exceeded

**Cause:** Function input/output exceeds 100 MB.

**Fix:** Use Volumes or cloud bucket mounts to pass large data instead of function arguments.

### Resource Exhausted

**Error:** `ResourceExhaustedError`

**Cause:** Exceeded scaling limits (2,000 pending inputs, 25,000 total inputs, or 200 req/sec).

**Fixes:**
1. Set `max_containers` to limit scaling
2. Use `@modal.concurrent` to handle more inputs per container
3. Use `@modal.batched` to group inputs
4. Implement backpressure in your client

### Volume "Busy" Error

**Cause:** Attempting `vol.reload()` while files are open.

**Fix:** Close all file handles before reloading:
```python
@app.function(volumes={"/data": vol})
def safe_read():
    # Read and close before reload
    with open("/data/file.txt") as f:
        data = f.read()
    vol.reload()  # Safe — no open handles
```

### Volume Changes Not Visible

**Cause:** Forgot to `commit()` after writing.

**Fix:** Always commit after writes:
```python
@app.function(volumes={"/data": vol})
def write():
    open("/data/out.txt", "w").write("hello")
    vol.commit()  # Required!
```

### Import Errors

**Error:** `ModuleNotFoundError` for remote-only packages

**Fix:** Import inside function body or use `Image.imports()`:
```python
# Option 1: Function-level import
@app.function(image=image)
def f():
    import pandas as pd  # Only available in container
    ...

# Option 2: Global import guard
with image.imports():
    import pandas as pd
```

### Web Server Not Reachable

**Cause:** Server binding to `127.0.0.1` instead of `0.0.0.0`.

**Fix:** For `@modal.web_server`, ensure your server binds to `0.0.0.0`:
```python
@modal.web_server(8000)
def server():
    subprocess.Popen("python -m http.server --bind 0.0.0.0 8000", shell=True)
```

### modal.Stub Error

**Error:** `modal.Stub is not available`

**Fix:** `modal.Stub` was renamed to `modal.App` in Modal 1.0:
```python
# Old (broken)
app = modal.Stub("my-app")

# New (correct)
app = modal.App("my-app")
```

---

## Debugging

### Interactive Shell

```bash
# Shell with default image
modal shell

# Shell with function's image and resources
modal shell app.py::my_function

# Shell with GPU
modal shell --gpu a100 --memory 32768

# Run a command and exit
modal shell -c 'nvidia-smi'
```

### Viewing Logs

```bash
# Deployed app logs
modal app logs my-app
modal app logs my-app -f              # Stream live
modal app logs my-app --tail 1000     # Last 1000 lines
modal app logs my-app --since 2h      # Last 2 hours
modal app logs my-app --source stderr # Only stderr

# Specific container logs
modal container logs ta-123456
modal container logs ta-123456 -f
```

### Exec into Running Container

```bash
modal container list                          # Find container ID
modal container exec ta-123456 -- /bin/bash   # Open shell
modal container exec ta-123456 -- nvidia-smi  # Run command
```

### Exception Handling

```python
import modal.exception

try:
    result = f.remote()
except modal.exception.FunctionTimeoutError:
    print("Timed out")
except modal.exception.ResourceExhaustedError:
    print("Too many requests")
except Exception as e:
    print(f"Error: {e}")
```

---

## Performance Issues

### Slow Cold Starts

1. Use `min_containers` or `buffer_containers` for warm pools
2. Move initialization to `@modal.enter()`, not the function body
3. Use smaller images (fewer/smaller packages)
4. Load large files concurrently in `@modal.enter()`
5. Increase `scaledown_window` to keep containers alive longer

### Low GPU Utilization

1. Use `@modal.batched` to group inputs for GPU processing
2. Use `@modal.concurrent` for I/O-bound sections
3. Profile with `nvidia-smi` inside the container
4. Ensure batch sizes are large enough

### Slow Data Access

1. Use Volumes for frequently-accessed data (2.5 GB/s)
2. Keep volumes under 50,000 files for best performance
3. Use cloud bucket mounts for large datasets
4. Pre-load data in `@modal.enter()` to avoid per-request latency

---

## Limits Reference

| Resource | Default | Maximum |
|----------|---------|---------|
| Function timeout | 300 sec | 86,400 sec (24h) |
| CPU cores | 0.125 | Varies |
| Memory | 128 MiB | Varies |
| Ephemeral disk | 512 GiB | 3 TiB |
| Volume inodes (v1) | — | 500,000 |
| Pending inputs | — | 2,000 |
| Total inputs | — | 25,000 |
| Spawn pending | — | 1,000,000 |
| Map concurrency | — | 1,000 |
| Rate limit | — | 200 req/sec (5x burst) |
| Request body | — | 4 GiB |
| gRPC payload | — | 100 MB |
| WebSocket message | — | 2 MiB |
| Exit handler grace | — | 30 sec |
| Parameter size | — | 16 KiB |

---

## Preemption

All Functions are preemptible by default. A preempted container is gracefully terminated and the input is retried.

**Best practices:**
- Design operations to be idempotent
- Use checkpoints for long-running work
- Use `@modal.exit()` for cleanup (30-second grace)

**Non-preemptible (CPU/Memory only, 3x cost):**
```python
@app.function(nonpreemptible=True)
def critical():
    ...
```

Not available for GPU Functions.

---

## Heartbeat Timeout

**Cause:** GIL held too long or container not responding.

**Fix:**
- Avoid long-running blocking operations without yielding
- Use subprocess for CPU-intensive work that holds the GIL
- Check for deadlocks in concurrent code

## Kernel Version Warning

gVisor reports kernel 4.4.0 but supports 5.15+ features. Warnings from tools checking kernel version can be safely ignored.
