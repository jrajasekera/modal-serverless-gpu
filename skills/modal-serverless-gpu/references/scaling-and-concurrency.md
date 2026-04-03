# Scaling and Concurrency

## Autoscaling

Every Function has an autoscaling container pool. Containers spin up when needed and spin down when idle. By default, Functions **scale to zero** — no cost when not in use.

### Parameters

```python
@app.function(
    max_containers=100,      # Upper limit on containers
    min_containers=2,        # Warm pool (always running)
    buffer_containers=5,     # Extra warm containers while active
    scaledown_window=300,    # Seconds idle before shutdown
)
def my_function():
    ...
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_containers` | No limit | Upper bound on container pool |
| `min_containers` | 0 | Always-warm containers (you pay for these) |
| `buffer_containers` | 0 | Extra warm containers while Function is active |
| `scaledown_window` | varies | Max idle seconds before container shutdown |

### Dynamic Updates (Without Redeployment)

```python
f = modal.Function.from_name("my-app", "inference")
f.update_autoscaler(min_containers=4, max_containers=50)
```

Updates are additive — only specified parameters change. Useful for time-of-day scaling (see Scheduling guide).

## Parallel Execution with .map()

```python
@app.function()
def process(item):
    return expensive_computation(item)

@app.local_entrypoint()
def main():
    inputs = range(1000)
    for result in process.map(inputs):
        print(result)
```

- Results are **ordered** same as inputs
- Each `.map()` invocation: max **1,000 concurrent inputs**
- Use `.starmap()` for multi-argument functions:

```python
@app.function()
def add(x, y):
    return x + y

results = list(add.starmap([(1, 2), (3, 4), (5, 6)]))
```

### Error Handling in .map()

```python
# Default: exceptions propagate immediately
for result in f.map(inputs):
    print(result)  # Raises on first error

# Capture exceptions as results
for result in f.map(inputs, return_exceptions=True):
    if isinstance(result, Exception):
        print(f"Error: {result}")
    else:
        print(result)
```

## Background Execution

### .spawn() — Single Input

```python
function_call = f.spawn(input_data)
# Do other work...
result = function_call.get()  # Block until done
```

### .spawn_map() — Batch Background

```python
@app.local_entrypoint()
def main():
    f.spawn_map(range(100_000))
    # Returns immediately. Use with: modal run --detach app.py
```

Up to **1,000,000 pending inputs** with `.spawn()`.

## Input Concurrency

Allow one container to handle multiple inputs simultaneously.

```python
@app.function()
@modal.concurrent(max_inputs=100)
def io_bound(url: str):
    return requests.get(url).text
```

| Parameter | Description |
|-----------|-------------|
| `max_inputs` | Max concurrent inputs per container |
| `target_inputs` | Autoscaler target (allows burst up to `max_inputs`) |

```python
@modal.concurrent(max_inputs=96, target_inputs=80)  # 20% burst headroom
```

**Sync functions** run in separate threads — must be **thread-safe**.
**Async functions** run as asyncio tasks — must **not block the event loop**.

**Gotcha:** Input cancellations in sync concurrent functions terminate the entire container. Use async for graceful cancellation.

## Dynamic Batching

Group inputs into batches for GPU throughput:

```python
@app.function(gpu="A100")
@modal.batched(max_batch_size=32, wait_ms=100)
async def embed(texts: list[str]) -> list[list[float]]:
    return model.encode(texts)

# Callers send individual inputs — batching is automatic
embedding = embed.remote("hello world")
```

| Parameter | Description |
|-----------|-------------|
| `max_batch_size` | Execute immediately when batch is full |
| `wait_ms` | Max wait after first input before executing partial batch |

**Rules:**
- Input and output must be lists of the same length
- Only one `@modal.batched` method per class

## Scaling Limits

| Limit | Value |
|-------|-------|
| Pending inputs (per function) | 2,000 |
| Total inputs (running + pending) | 25,000 |
| Pending `.spawn()` jobs | 1,000,000 |
| Concurrent `.map()` inputs | 1,000 |
| Requests/sec per workspace | 200 (5x burst) |

Exceeding limits returns `Resource Exhausted` error or HTTP 429.

## Cold Start Optimization

1. **`min_containers`** — keep warm containers always running
2. **`buffer_containers`** — extra warm containers while Function is active
3. **`scaledown_window`** — keep containers alive longer between inputs
4. **`@modal.enter()`** — move initialization out of the request path
5. **Load files concurrently** — download multiple model shards in parallel
6. **Smaller images** — fewer layers = faster cold start

## Container Lifecycle

- Containers are **reused** across invocations (side effects persist)
- Use `single_use_containers=True` for fresh containers per input
- Exit handlers get 30-second grace period
- All functions are **preemptible** by default (retried automatically)
- Use `nonpreemptible=True` for critical work (3x cost multiplier, CPU/Memory only)
