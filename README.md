# Modal Serverless GPU Skill

An agent skill providing comprehensive guidance for deploying Python functions on **Modal**, a serverless cloud platform with GPU access, web endpoints, and automatic scaling.

## What This Skill Covers

- Getting started with Modal (install, auth, first app)
- GPU configuration (T4 through B200, multi-GPU, fallbacks)
- Container images (Python packages, Dockerfiles, caching)
- Functions and classes (lifecycle hooks, parameters, invocation)
- Volumes and storage (persistent data, cloud bucket mounts)
- Web endpoints (FastAPI, Flask, streaming, authentication)
- Scheduling (cron, periodic, dynamic autoscaler)
- Scaling and concurrency (autoscaling, map, batching)
- Secrets and networking (tunnels, proxies, i6pn)
- Deployment (CI/CD, rollbacks, environments)
- Troubleshooting (common errors, debugging, limits)

## Installation

### Hermes Agent

```bash
hermes skills install jrajasekera/modal-serverless-gpu/skills/modal-serverless-gpu
```

### Manual

Copy `skills/modal-serverless-gpu/` into your agent's skills directory.

## Structure

```
skills/modal-serverless-gpu/
  SKILL.md                              # Main skill instructions
  skill.yaml                            # Metadata
  references/
    getting-started.md                  # Install, auth, CLI, first app
    functions-and-classes.md            # Functions, classes, lifecycle, batching
    images.md                           # Container images, packages, Docker
    gpu-configuration.md                # GPU types, multi-GPU, selection guide
    volumes-and-storage.md              # Volumes, cloud buckets, persistence
    web-endpoints.md                    # FastAPI, ASGI/WSGI, streaming, auth
    scheduling.md                       # Cron, periodic, autoscaler updates
    scaling-and-concurrency.md          # Autoscaling, map, concurrent, batched
    secrets-and-networking.md           # Secrets, tunnels, proxies, i6pn
    deployment.md                       # Deploy, rollback, CI/CD, environments
    troubleshooting.md                  # Common errors, debugging, limits
```

## License

MIT
