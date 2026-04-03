# Deployment

## Deploying an App

```bash
modal deploy app.py
modal deploy -m my_package.my_module
modal deploy --name my-app app.py
```

Deployed apps persist indefinitely until stopped. They get stable web endpoint URLs and active schedules.

## Deployment Strategies

```bash
modal deploy --strategy rolling app.py    # Zero-downtime (default)
modal deploy --strategy recreate app.py   # Recreate all containers
```

### Rolling Update Process

1. New images build (existing version handles requests during build)
2. Build errors abort deployment — no changes applied
3. New containers start alongside old ones
4. Old containers stop accepting new requests, finish ongoing ones
5. Warm pool containers are cycled

## Deployment Names

The app name (from `modal.App(name="...")`) determines the deployment identity. Re-deploying with the same name updates in place.

```python
app = modal.App(name="inference-service")
```

## Tagging Deployments

```bash
modal deploy --tag v1.2.3 app.py
```

Tags are metadata for tracking — useful with billing reports.

## Streaming Logs

```bash
modal deploy --stream-logs app.py
```

## Viewing Deployments

```bash
modal app list           # List all apps
modal app history my-app # Deployment history
modal app dashboard my-app  # Open in browser
```

## Rollbacks (Team/Enterprise)

```bash
modal app rollback my-app        # Previous version
modal app rollback my-app v3     # Specific version
```

Rollbacks appear as new deployments (incremented version number) that restore the previous state.

## Stopping Apps

```bash
modal app stop my-app
```

**This is destructive and irreversible.** The app must be redeployed from source to restart. Associated objects will eventually be garbage collected.

## Invoking Deployed Functions

### From Python

```python
# Look up by app and function name
f = modal.Function.from_name("my-app", "predict")
result = f.remote(input_data)

# Map over inputs
results = list(f.map(batch_inputs))

# Fire and forget
call = f.spawn(input_data)
```

### Classes

```python
cls = modal.Cls.from_name("my-app", "InferenceServer")
obj = cls()  # or cls(param="value") for parametrized
result = obj.predict.remote("hello")
```

### Via HTTPS

Any function with `@modal.fastapi_endpoint()`, `@modal.asgi_app()`, etc. gets a stable HTTPS URL.

## CI/CD

### GitHub Actions

```yaml
name: Deploy to Modal
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      MODAL_TOKEN_ID: ${{ secrets.MODAL_TOKEN_ID }}
      MODAL_TOKEN_SECRET: ${{ secrets.MODAL_TOKEN_SECRET }}
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install modal
      - run: modal deploy -m my_package.app
```

### Environment-Specific Deployments

```yaml
      - run: MODAL_ENVIRONMENT=production modal deploy app.py
```

## Environments

Isolated namespaces for secrets, volumes, and apps:

```bash
modal environment create staging
modal environment create production
modal environment list
modal environment delete staging
```

```bash
# Deploy to specific environment
MODAL_ENVIRONMENT=staging modal deploy app.py

# Set default
modal config set-environment production
```

## Billing and Cost Attribution

```python
app = modal.App(name="inference", tags={"team": "ml", "project": "llm"})
```

```bash
modal billing report --for "last month" --tag-names team,project
modal billing report --for today --resolution h --csv > report.csv
```

## Container Management

```bash
modal container list                     # List running containers
modal container list --app-id ap-xxx     # Filter by app
modal container logs ta-123456           # Fetch logs
modal container logs ta-123456 -f        # Stream logs
modal container exec ta-123456 -- bash   # Exec into container
modal container stop ta-123456           # Stop container
```
