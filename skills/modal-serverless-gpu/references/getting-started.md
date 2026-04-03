# Getting Started

## Installation

```bash
pip install modal
```

## Authentication

```bash
modal setup
```

This opens a browser for GitHub-based signup/login. You get **$30/month in free credits**.

For non-interactive auth (CI/CD):
```bash
modal token set --token-id <id> --token-secret <secret>
```

## Your First App

```python
import modal

app = modal.App("hello-world")

@app.function()
def hello():
    print("Hello from Modal!")
    return 42

@app.local_entrypoint()
def main():
    result = hello.remote()
    print(f"Got: {result}")
```

Run it:
```bash
modal run hello.py
```

## Key CLI Commands

| Command | Description |
|---------|-------------|
| `modal run app.py` | Run ephemeral app (stops when script exits) |
| `modal run app.py --detach` | Run ephemeral but keep alive after disconnect |
| `modal run app.py::app.func` | Run a specific function |
| `modal run -m package.module` | Run from Python module path |
| `modal serve app.py` | Serve web endpoints with hot-reload (dev mode) |
| `modal deploy app.py` | Deploy persistently |
| `modal deploy --name my-app app.py` | Deploy with explicit name |
| `modal shell` | Interactive shell in a container |
| `modal shell app.py::my_func` | Shell with a function's image/resources |
| `modal shell --gpu a100` | Shell with GPU |
| `modal app list` | List deployed apps |
| `modal app logs my-app` | View logs |
| `modal app logs my-app -f` | Stream live logs |
| `modal app stop my-app` | Stop app (destructive, irreversible) |

## Local Entrypoints

The `@app.local_entrypoint()` decorator marks a function that runs on your local machine and orchestrates remote calls.

```python
@app.local_entrypoint()
def main(count: int = 10, name: str = "world"):
    # Primitive-typed args are auto-parsed as CLI options
    for result in hello.map(range(count)):
        print(result)
```

```bash
modal run app.py --count 20 --name "modal"
```

For custom argument parsing, accept `*arglist`:
```python
@app.function()
def train(*arglist):
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument("--lr", type=float, default=1e-4)
    args = parser.parse_args(args=arglist)
```

## Ephemeral vs Deployed Apps

| Aspect | Ephemeral (`modal run`) | Deployed (`modal deploy`) |
|--------|------------------------|--------------------------|
| Lifetime | Duration of script | Until explicitly stopped |
| Web endpoints | Temporary URLs with `-dev` suffix | Stable permanent URLs |
| Schedules | Don't activate | Active |
| Use case | Development, one-off jobs | Production services |

## Project Structure

Organize as a Python package:
```
my_project/
  __init__.py
  app.py
  inference.py
  training.py
```

```bash
modal deploy -m my_project.app
```

Compose multiple apps:
```python
app = modal.App("full-app").include(inference_app).include(training_app)
```

## Configuration

Modal config lives at `~/.modal.toml`. Key settings:

```bash
modal config show                     # View current config
modal config set-environment prod     # Set default environment
modal profile list                    # List profiles
modal profile activate my-profile    # Switch profile
```

## Environments

Environments provide isolated namespaces for secrets, volumes, and deployments:

```bash
modal environment list
modal environment create staging
modal environment delete staging
```

Set per-command: `MODAL_ENVIRONMENT=staging modal deploy app.py`
