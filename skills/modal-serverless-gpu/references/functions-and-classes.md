# Functions and Classes

## Functions

A Function is an independent unit that scales up and down. When no inputs exist, no containers run and you are not charged.

```python
@app.function()
def f():
    print("Hello world!")
```

### Invocation Methods

```python
# Run remotely, wait for result
result = f.remote()

# Run locally (same process)
result = f.local()

# Parallel map over inputs
results = list(f.map(range(100)))

# Multi-arg parallel map
results = list(f.starmap([(1, 2), (3, 4)]))

# Fire and forget
function_call = f.spawn()
result = function_call.get()  # Get result later

# Streaming generator
for chunk in f.remote_gen():
    print(chunk)
```

### Key Parameters

```python
@app.function(
    cpu=8.0,                       # CPU cores (default 0.125)
    memory=32768,                  # RAM in MiB (default 128)
    gpu="A100",                    # GPU type
    timeout=3600,                  # Max seconds (default 300, max 86400)
    image=my_image,                # Container image
    secrets=[secret1, secret2],    # Credential injection
    volumes={"/data": vol},        # Persistent storage
    schedule=modal.Cron("0 * * *"),# Scheduled execution
    max_containers=10,             # Scaling limit
    min_containers=1,              # Warm pool
    buffer_containers=3,           # Warm buffer while active
    scaledown_window=300,          # Idle seconds before shutdown
    retries=3,                     # Auto retry count
    ephemeral_disk=1048576,        # Disk MiB (default 512 GiB)
    single_use_containers=True,    # Fresh container per input
)
def my_func():
    ...
```

CPU and memory accept tuples for request vs limit:
```python
@app.function(cpu=(1.0, 4.0), memory=(1024, 2048))
def f():
    ...
```

### Calling Deployed Functions

```python
# Look up a deployed function by app name
f = modal.Function.from_name("my-app", "my_function")
result = f.remote(42)
```

---

## Classes (Cls)

Classes provide stateful containers with lifecycle hooks. Use for model serving, database connections, or any workload that benefits from one-time initialization.

```python
@app.cls(gpu="A100")
class ModelServer:
    @modal.enter()
    def load_model(self):
        # Runs once when container starts
        self.model = load_my_model()

    @modal.method()
    def predict(self, text: str) -> str:
        return self.model.generate(text)

    @modal.exit()
    def cleanup(self):
        # Runs when container stops (30-second grace period)
        self.model.cleanup()
```

### Lifecycle Hooks

| Decorator | When It Runs | Use For |
|-----------|-------------|---------|
| `@modal.enter()` | Container startup (once) | Loading models, opening connections |
| `@modal.method()` | Each invocation | Request handling |
| `@modal.exit()` | Container shutdown | Cleanup (30-second grace period) |

```python
@app.cls()
class ETLPipeline:
    @modal.enter()
    def open_connection(self):
        self.conn = psycopg2.connect(os.environ["DATABASE_URI"])

    @modal.method()
    def process(self, data):
        # Use self.conn
        pass

    @modal.exit()
    def close_connection(self):
        self.conn.close()
```

### Parametrized Classes

Each unique parameter combination gets its own container pool.

```python
@app.cls()
class ModelServer:
    model_name: str = modal.parameter()
    quantized: bool = modal.parameter(default=False)

    @modal.enter()
    def load(self):
        self.model = load_model(self.model_name, self.quantized)

    @modal.method()
    def generate(self, prompt: str) -> str:
        return self.model(prompt)

@app.local_entrypoint()
def main():
    # Each creates a separate container pool
    llama = ModelServer(model_name="llama-3.1-8b")
    mistral = ModelServer(model_name="mistral-7b", quantized=True)

    print(llama.generate.remote("Hello"))
    print(mistral.generate.remote("Hello"))
```

**Constraints:**
- Supported types: `str`, `int`, `bool`, `bytes`
- Total parameter size: max 16 KiB
- Creation rate: 1/sec (burst to 1,000)

### Web Endpoints on Classes

Replace `@modal.method()` with the web decorator:

```python
@app.cls(gpu="A100")
class InferenceServer:
    @modal.enter()
    def load(self):
        self.model = load_model()

    @modal.fastapi_endpoint()
    def predict(self, request: Request):
        data = request.json()
        return self.model(data)
```

### Calling Deployed Classes

```python
cls = modal.Cls.from_name("my-app", "ModelServer")
obj = cls(model_name="llama-3.1-8b")
result = obj.generate.remote("Hello")
```

---

## Input Concurrency

Allow a single container to handle multiple inputs simultaneously.

```python
@app.function()
@modal.concurrent(max_inputs=100)
def io_bound_work(url: str):
    # Must be thread-safe (runs in separate threads)
    return requests.get(url).text
```

For classes:
```python
@app.cls()
@modal.concurrent(max_inputs=100)
class Server:
    @modal.method()
    def handle(self, request):
        ...
```

**Parameters:**
- `max_inputs` — maximum concurrent inputs per container
- `target_inputs` — autoscaler target (allows burst up to `max_inputs`)

```python
@modal.concurrent(max_inputs=96, target_inputs=80)  # 20% burst headroom
```

**Important:**
- Sync functions use threads — must be thread-safe
- Async functions use asyncio tasks — must not block the event loop
- Input cancellations in sync functions terminate the entire container

---

## Dynamic Batching

Accumulate inputs and process in batches for GPU throughput.

```python
@app.function(gpu="A100")
@modal.batched(max_batch_size=32, wait_ms=100)
async def embed(texts: list[str]) -> list[list[float]]:
    # Receives a batch of inputs, returns a batch of outputs
    return model.encode(texts)

# Callers send single inputs — batching is automatic
result = embed.remote("hello world")
```

**Rules:**
- Inputs/outputs must be lists of the same length
- Only one `@modal.batched` method per class
- Cannot combine with regular `@modal.method()` in the same class
