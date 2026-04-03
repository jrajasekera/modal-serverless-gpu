# Volumes and Storage

## Modal Volumes

High-performance distributed filesystem. Designed for write-once, read-many I/O (model weights, datasets). Up to 2.5 GB/s bandwidth.

### Creating a Volume

```bash
# CLI
modal volume create my-volume
```

```python
# Code (lazy creation)
vol = modal.Volume.from_name("my-volume", create_if_missing=True)
```

### Using a Volume

```python
vol = modal.Volume.from_name("my-volume")

@app.function(volumes={"/data": vol})
def write_data():
    with open("/data/output.txt", "w") as f:
        f.write("hello")
    vol.commit()  # REQUIRED to persist changes
```

### Commit and Reload (Critical Concept)

Unlike a normal filesystem, you must explicitly persist and sync:

| Operation | What It Does |
|-----------|-------------|
| `vol.commit()` | Persist changes so other containers can see them |
| `vol.reload()` | Fetch latest changes from other containers |

Background commits run every few seconds and on container shutdown, but **explicit commits are recommended** for reliability.

```python
@app.function(volumes={"/data": vol})
def writer():
    open("/data/result.txt", "w").write("done")
    vol.commit()  # Persist immediately

@app.function(volumes={"/data": vol})
def reader():
    vol.reload()  # Get latest from other containers
    return open("/data/result.txt").read()
```

**Gotchas:**
- During `reload()`, the volume appears empty to the container
- Cannot reload when files are open ("volume busy" error)
- Concurrent writes to the **same file** should be avoided (last write wins)
- Limit ~5 concurrent commits

### Uploading from Local

```python
vol = modal.Volume.from_name("my-volume")

with vol.batch_upload() as batch:
    batch.put_file("local-file.txt", "/remote/file.txt")
    batch.put_directory("./local-dir/", "/remote/dir/")
    batch.put_file(io.BytesIO(b"data"), "/remote/bytes.bin")
```

### CLI File Operations

```bash
modal volume ls my-volume /path
modal volume put my-volume local.txt /remote/path/
modal volume get my-volume /remote/file.txt local.txt
modal volume rm my-volume /path/to/file
modal volume rm -r my-volume /path/to/dir/
modal volume cp my-volume /src /dest
```

### Volume Management

```bash
modal volume list
modal volume create my-volume
modal volume delete my-volume
modal volume rename old-name new-name
```

### Ad Hoc Shell

```bash
modal shell --volume my-volume
# Volumes mount under /mnt
ls /mnt/my-volume/
```

### Performance Limits

- Best with <50,000 files/directories
- Hard limit: 500,000 inodes per Volume (v1)
- Latency scales linearly with file count

### Model Serving Pattern

```python
volume = modal.Volume.from_name("model-store")

@app.function(volumes={"/models": volume}, gpu="A100")
def train_and_save():
    model = train()
    model.save("/models/latest/")
    volume.commit()

@app.cls(volumes={"/models": volume}, gpu="L40S")
class Inference:
    @modal.enter()
    def load(self):
        self.model = load_model("/models/latest/")

    @modal.method()
    def predict(self, text):
        return self.model(text)
```

### HuggingFace Checkpointing Pattern

```python
volume = modal.Volume.from_name("training-checkpoints")

@app.function(gpu="A100", timeout=7200, volumes={"/vol": volume})
def finetune():
    from transformers import Trainer, TrainingArguments
    args = TrainingArguments(
        output_dir="/vol/checkpoints",
        save_steps=500,
    )
    trainer = Trainer(model=model, args=args, ...)
    trainer.train()
    volume.commit()
```

---

## Cloud Bucket Mounts

Mount S3, GCS, or Cloudflare R2 buckets as local filesystems.

### S3

```python
s3_creds = modal.Secret.from_dict({
    "AWS_ACCESS_KEY_ID": "...",
    "AWS_SECRET_ACCESS_KEY": "...",
    "AWS_REGION": "us-east-1",
})

@app.function(
    volumes={"/s3": modal.CloudBucketMount("my-bucket", secret=s3_creds)}
)
def read_s3():
    files = os.listdir("/s3")
    data = open("/s3/data.csv").read()
```

### With OIDC (No Manual Secrets)

```python
@app.function(
    volumes={
        "/s3": modal.CloudBucketMount(
            "my-bucket",
            oidc_auth_role_arn="arn:aws:iam::123456789:role/my-role",
        )
    }
)
def read_s3():
    ...
```

### Path Prefix (Subdirectory)

```python
mount = modal.CloudBucketMount("my-bucket", key_prefix="data/v2/", secret=creds)
```

### Read-Only

```python
mount = modal.CloudBucketMount("my-bucket", secret=creds, read_only=True)
```

### Limitations (Inherited from AWS Mountpoint)

- Files cannot be opened in append mode
- No `seek` + write (no arbitrary offset writes)
- Must open in truncate mode to write
- Renaming files not supported

---

## Ephemeral Disk

Every container has ephemeral local disk. Data is lost when the container stops.

```python
@app.function(ephemeral_disk=1048576)  # 1 TiB in MiB
def large_disk_work():
    # Write to /tmp or any path
    ...
```

- Default: 512 GiB
- Maximum: 3 TiB (3,145,728 MiB)
- Disk usage increases memory billing at 20:1 ratio

---

## Volumes v2 (Beta)

Improvements over v1:
- No file count limit
- Concurrent writes from hundreds of containers
- Improved random access performance
- HIPAA compliant

```bash
modal volume create --version=2 my-v2-volume
```

```python
vol = modal.Volume.from_name("my-v2-volume", create_if_missing=True, version=2)
```

**Not yet recommended for mission-critical data.**
