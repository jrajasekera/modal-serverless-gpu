# Container Images

## What Are Images?

Images are filesystem snapshots that containers run from. Default: Debian Linux with Python matching your local version. Modal uses the gVisor container runtime.

## Building Images (Method Chaining)

Each method call creates a cached layer. Put frequently-changing layers last.

```python
image = (
    modal.Image.debian_slim(python_version="3.13")
    .apt_install("git", "curl")
    .pip_install("torch==2.5.0", "transformers")
    .env({"MY_VAR": "value"})
    .run_commands("echo 'ready'")
)

app = modal.App("my-app", image=image)
```

## Adding Python Packages

### uv_pip_install (Recommended — Faster)

```python
image = modal.Image.debian_slim().uv_pip_install("pandas==2.2.0", "numpy")
```

### pip_install (Fallback)

```python
image = modal.Image.debian_slim().pip_install("pandas==2.2.0", "numpy")
```

**Always pin versions** for reproducibility: `"torch==2.5.0"` not `"torch"`.

## System Packages

```python
image = modal.Image.debian_slim().apt_install("git", "curl", "ffmpeg")
```

## Environment Variables

```python
image = modal.Image.debian_slim().env({"PORT": "8080", "DEBUG": "false"})
```

## Shell Commands

```python
image = (
    modal.Image.debian_slim()
    .apt_install("git")
    .run_commands("git clone https://github.com/example/repo")
)
```

## Adding Local Files

```python
# Add a directory
image = modal.Image.debian_slim().add_local_dir("./config", remote_path="/app/config")

# Add a single file
image = modal.Image.debian_slim().add_local_file("model.py", remote_path="/app/model.py")

# Add a Python module (by import name, not path)
image = modal.Image.debian_slim().add_local_python_source("my_module")
```

By default, files are added at container startup (fast redeploy). Use `copy=True` to bake into the image (needed if later build steps depend on them).

## Running Python During Build

```python
def download_model():
    from huggingface_hub import snapshot_download
    snapshot_download("meta-llama/Llama-3.1-8B", local_dir="/models/llama")

image = (
    modal.Image.debian_slim()
    .pip_install("huggingface_hub")
    .run_function(
        download_model,
        secrets=[modal.Secret.from_name("huggingface")],
    )
)
```

`run_function` accepts the same kwargs as `@app.function()` — volumes, secrets, GPU, etc.

### GPU During Build

Some packages need GPU at install time:
```python
image = modal.Image.debian_slim().pip_install("bitsandbytes", gpu="H100")
```

## Using Existing Docker Images

### Public Registry

```python
image = modal.Image.from_registry("nvidia/cuda:12.2.0-devel-ubuntu22.04")
```

If the image lacks Python/pip:
```python
image = modal.Image.from_registry("ubuntu:22.04", add_python="3.11")
```

### Private Docker Hub

Create a Modal secret with `REGISTRY_USERNAME` and `REGISTRY_PASSWORD`, then:
```python
image = modal.Image.from_registry(
    "my-org/my-image:latest",
    secret=modal.Secret.from_name("dockerhub-credentials"),
)
```

### AWS ECR

```python
image = modal.Image.from_aws_ecr(
    "000000000000.dkr.ecr.us-east-1.amazonaws.com/my-image:latest",
    secret=modal.Secret.from_name("aws-credentials"),
)
```

### From Dockerfile

```python
image = modal.Image.from_dockerfile("Dockerfile")
```

**Caveats:**
- `ENTRYPOINT` must include `exec "$@"` for Modal's entrypoint to work
- `ONBUILD`, `STOPSIGNAL`, `VOLUME` not yet supported

## Conda / Mamba

```python
image = (
    modal.Image.micromamba()
    .micromamba_install("pytorch", "cudatoolkit", channels=["conda-forge", "pytorch"])
)
```

## Handling Remote-Only Packages

Import inside function bodies to avoid local `ImportError`:
```python
@app.function(image=image)
def process():
    import pandas as pd  # Only available in the container
    return pd.DataFrame()
```

Or use `Image.imports()` for global scope:
```python
with image.imports():
    import pandas as pd

@app.function(image=image)
def process():
    return pd.DataFrame()
```

## Image Caching

- Each method call is a cached layer
- Breaking cache on one layer cascades to all subsequent layers
- **Put stable layers first, changing layers last**

Force rebuild when needed:
```python
image = modal.Image.debian_slim().pip_install("my-pkg", force_build=True)
```

Or via environment variable:
```bash
MODAL_FORCE_BUILD=1 modal run app.py    # Rebuild + invalidate cache
MODAL_IGNORE_CACHE=1 modal run app.py   # Rebuild without invalidating
```

## Common Image Patterns

### ML Inference

```python
image = (
    modal.Image.debian_slim(python_version="3.11")
    .pip_install("torch==2.5.0", "transformers==4.45.0", "accelerate")
    .run_function(download_model, secrets=[hf_secret])
)
```

### Data Science

```python
image = (
    modal.Image.debian_slim()
    .apt_install("libpq-dev")
    .pip_install("pandas", "sqlalchemy", "psycopg2-binary")
)
```

### Web Server

```python
image = (
    modal.Image.debian_slim()
    .pip_install("fastapi[standard]", "uvicorn")
)
```
