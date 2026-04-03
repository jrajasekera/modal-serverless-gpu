# Web Endpoints

## Simple Endpoints

```python
image = modal.Image.debian_slim().pip_install("fastapi[standard]")

@app.function(image=image)
@modal.fastapi_endpoint()
def hello():
    return "Hello world!"
```

**Development (hot-reload):** `modal serve app.py`
**Production:** `modal deploy app.py`

### GET with Query Parameters

```python
@app.function(image=image)
@modal.fastapi_endpoint()
def square(x: int):
    return {"square": x ** 2}
```
```bash
curl "https://workspace--app-square.modal.run?x=42"
```

### POST with JSON Body

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    qty: int = 1

@app.function(image=image)
@modal.fastapi_endpoint(method="POST")
def process(item: Item):
    return {"name": item.name, "total": item.qty * 10}
```
```bash
curl -X POST -H 'Content-Type: application/json' \
  --data '{"name": "widget", "qty": 5}' \
  https://workspace--app-process.modal.run
```

## Full ASGI Apps (FastAPI, Starlette)

```python
@app.function(image=image)
@modal.concurrent(max_inputs=100)
@modal.asgi_app()
def web():
    from fastapi import FastAPI, Request
    web_app = FastAPI()

    @web_app.get("/")
    async def root():
        return {"status": "ok"}

    @web_app.post("/predict")
    async def predict(request: Request):
        data = await request.json()
        return {"result": process(data)}

    return web_app
```

### With Lifespan

```python
@app.function(image=image)
@modal.asgi_app()
def web():
    from fastapi import FastAPI

    def lifespan(app: FastAPI):
        print("Starting up")
        yield
        print("Shutting down")

    web_app = FastAPI(lifespan=lifespan)
    return web_app
```

## WSGI Apps (Flask, Django)

```python
@app.function(image=modal.Image.debian_slim().pip_install("flask"))
@modal.concurrent(max_inputs=100)
@modal.wsgi_app()
def web():
    from flask import Flask, request
    web_app = Flask(__name__)

    @web_app.post("/echo")
    def echo():
        return request.json

    return web_app
```

## Non-ASGI Web Servers

For servers that manage their own HTTP (e.g., Gradio, Streamlit):

```python
@app.function()
@modal.concurrent(max_inputs=100)
@modal.web_server(8000)
def my_server():
    import subprocess
    subprocess.Popen("python -m http.server -d / 8000", shell=True)
```

**Must bind to `0.0.0.0`**, not `127.0.0.1`.

## Streaming Endpoints

```python
from fastapi.responses import StreamingResponse

@app.function(image=image)
@modal.fastapi_endpoint()
def stream():
    def generate():
        for i in range(10):
            yield f"data: chunk {i}\n\n"
            import time; time.sleep(0.5)
    return StreamingResponse(generate(), media_type="text/event-stream")
```

### Streaming from GPU Function

```python
@app.function(gpu="A100")
def generate_text(prompt: str):
    for token in model.stream(prompt):
        yield token

@app.function(image=image)
@modal.fastapi_endpoint(method="POST")
def api(request: dict):
    from fastapi.responses import StreamingResponse
    return StreamingResponse(
        generate_text.remote_gen(request["prompt"]),
        media_type="text/event-stream",
    )
```

## Authentication

### Proxy Auth Tokens (Modal-native)

```python
@app.function()
@modal.fastapi_endpoint(requires_proxy_auth=True)
def private():
    return "authenticated!"
```

Client must send `Modal-Key` and `Modal-Secret` headers.

### Custom Bearer Token

```python
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

auth = HTTPBearer()

@app.function(secrets=[modal.Secret.from_name("api-token")])
@modal.fastapi_endpoint()
async def protected(token: HTTPAuthorizationCredentials = Depends(auth)):
    if token.credentials != os.environ["AUTH_TOKEN"]:
        raise HTTPException(status_code=401)
    return "success"
```

## WebSockets

Supported with `@modal.web_server`, `@modal.asgi_app`, and `@modal.wsgi_app`. Max message size: 2 MiB. Use `@modal.concurrent` for multiple simultaneous connections.

## URL Structure

Format: `https://<workspace>--<label>.modal.run`

- Ephemeral apps get `-dev` suffix
- Custom labels: `@modal.fastapi_endpoint(label="my-api")`
- Custom domains (Team/Enterprise): `custom_domains=["api.example.com"]`

## Limits

| Limit | Value |
|-------|-------|
| Request body | Up to 4 GiB |
| Response body | Unlimited |
| WebSocket message | 2 MiB |
| Rate limit | 200 req/sec per workspace (5x burst) |
| HTTP timeout | 150 seconds (303 redirect for longer) |
| Exceeding rate limit | HTTP 429 |

## Client IP

```python
@app.function()
@modal.fastapi_endpoint()
def get_ip(request: Request):
    return f"Your IP: {request.client.host}"
```
