# Secrets and Networking

## Secrets

Secrets securely inject credentials into containers as environment variables.

### Creating Secrets

**Dashboard:** [modal.com/secrets](https://modal.com/secrets) — templates for HuggingFace, Postgres, MongoDB, W&B, etc.

**CLI:**
```bash
modal secret create my-secret KEY1=value1 KEY2=value2
modal secret create my-secret --from-dotenv .env
modal secret create my-secret --from-json secrets.json
modal secret list
modal secret delete my-secret
```

### Using Secrets

```python
@app.function(secrets=[modal.Secret.from_name("my-secret")])
def use_secret():
    import os
    api_key = os.environ["API_KEY"]
```

### Multiple Secrets

Applied in order — later values override earlier for the same key:

```python
@app.function(secrets=[
    modal.Secret.from_name("base-config"),
    modal.Secret.from_name("override-config"),
])
def f():
    ...
```

### Inline Secrets

```python
# From dict (useful for forwarding local env vars)
secret = modal.Secret.from_dict({"API_KEY": os.environ["LOCAL_API_KEY"]})

# From .env file
secret = modal.Secret.from_dotenv()
```

### Reserved Environment Variables

These are set automatically in every container and cannot be overridden:

| Variable | Description |
|----------|-------------|
| `MODAL_CLOUD_PROVIDER` | AWS, GCP, or OCI |
| `MODAL_IMAGE_ID` | Container image ID |
| `MODAL_REGION` | Geographic region (e.g., `us-east-1`) |
| `MODAL_TASK_ID` | Container ID |
| `MODAL_ENVIRONMENT` | Modal Environment name |
| `MODAL_IS_REMOTE` | `'1'` in remote containers |
| `MODAL_IDENTITY_TOKEN` | OIDC token for the Function identity |

---

## Tunnels

Expose TCP ports from containers to the public internet:

```python
@app.function()
def run_service():
    with modal.forward(8000) as tunnel:
        print(f"URL: {tunnel.url}")
        # Start a server on port 8000
        start_server(port=8000)
```

- Automatic TLS termination
- No additional charge (pay only for container resources)
- URLs are cryptographically random but public

### Jupyter Notebook Example

```python
@app.function(gpu="A100", timeout=3600)
def jupyter():
    import secrets as sec
    token = sec.token_urlsafe(13)
    with modal.forward(8888) as tunnel:
        print(f"Jupyter: {tunnel.url}/?token={token}")
        subprocess.run([
            "jupyter", "lab", "--no-browser", "--allow-root",
            "--ip=0.0.0.0", "--port=8888",
        ], env={**os.environ, "JUPYTER_TOKEN": token})
```

### Unencrypted TCP Tunnels

```python
with modal.forward(8000, unencrypted=True) as tunnel:
    host, port = tunnel.tcp_socket
    print(f"Connect: nc {host} {port}")
```

---

## Proxies (Beta)

Secure tunnel with static IP exit nodes. Team/Enterprise plans only.

```python
@app.function(proxy=modal.Proxy.from_name("my-proxy"))
def with_static_ip():
    # Outbound traffic uses static IP
    subprocess.run(["curl", "-s", "ifconfig.me"])
```

- Up to 5 static IPs per proxy
- Uses WireGuard encryption
- Works with Functions and Sandboxes

---

## Cluster Networking (i6pn)

Private container-to-container networking with >=50 Gbps bandwidth via IPv6.

```python
@app.function(i6pn=True)
def cluster_node():
    import socket
    addr = socket.getaddrinfo("i6pn.modal.local", None, socket.AF_INET6)[0][4][0]
    print(f"My i6pn address: {addr}")
```

**Properties:**
- Workspace-private (only your containers can communicate)
- Region-scoped (containers must be in the same region)
- Use `modal.Dict` or `modal.Queue` to share addresses between containers

### Multi-GPU Training Cluster

```python
@app.function(gpu="H100", i6pn=True)
def training_worker():
    # Containers can communicate directly over i6pn
    # Use for distributed training with NCCL/Gloo
    ...
```
