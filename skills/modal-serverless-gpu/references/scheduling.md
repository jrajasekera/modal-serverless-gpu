# Scheduling

## Overview

Modal supports scheduled execution of functions via `modal.Period` and `modal.Cron`. Schedules only activate on **deployed** apps (`modal deploy`), not ephemeral apps (`modal run`).

## modal.Period

Run at fixed intervals:

```python
@app.function(schedule=modal.Period(hours=1))
def hourly_job():
    print("Running every hour")
```

```python
modal.Period(days=1)          # Once per day
modal.Period(hours=5)         # Every 5 hours
modal.Period(minutes=15)      # Every 15 minutes
modal.Period(seconds=30)      # Every 30 seconds
```

**Constructor parameters:** `years`, `months`, `weeks`, `days`, `hours`, `minutes`, `seconds` (only `seconds` accepts float).

**Caveat:** Period schedules **reset on redeployment**. The schedule runs X time after the most recent deployment, not from the original schedule. Use `modal.Cron` for stable schedules.

**Date handling:**
- `days=1` triggers at the same time every day (handles DST and leap seconds)
- `months=1` triggers on the same day each month

## modal.Cron

Standard cron syntax with timezone support:

```python
@app.function(schedule=modal.Cron("0 9 * * 1-5"))  # Weekdays at 9am UTC
def weekday_report():
    ...

@app.function(schedule=modal.Cron("*/15 * * * *"))  # Every 15 minutes
def frequent_check():
    ...

@app.function(schedule=modal.Cron("0 6 * * *", timezone="America/New_York"))
def morning_job():
    ...
```

Default timezone is UTC. Uses standard [crontab](https://crontab.guru/) syntax:

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-7, 0 and 7 are Sunday)
│ │ │ │ │
* * * * *
```

## Activating Schedules

Schedules only activate on deployed apps:

```bash
modal deploy app.py
```

Or programmatically:
```python
if __name__ == "__main__":
    app.deploy()
```

## Monitoring

View past executions at [modal.com/apps](https://modal.com/apps).

**Schedules cannot be paused.** To stop a schedule, remove it from the code and redeploy. You can manually trigger a scheduled function via the "run now" button in the dashboard.

## Dynamic Autoscaler Updates on Schedule

Adjust warm pool size based on time of day:

```python
@app.function(gpu="L40S", min_containers=0)
def inference():
    ...

@app.function(schedule=modal.Cron("0 6 * * *", timezone="America/New_York"))
def morning_warmup():
    inference.update_autoscaler(min_containers=4)

@app.function(schedule=modal.Cron("0 22 * * *", timezone="America/New_York"))
def evening_cooldown():
    inference.update_autoscaler(min_containers=0)
```

## Common Patterns

### Daily Data Pipeline

```python
@app.function(
    schedule=modal.Cron("0 2 * * *"),  # 2am UTC daily
    timeout=3600,
    secrets=[modal.Secret.from_name("database")],
)
def daily_etl():
    extract_data()
    transform_data()
    load_data()
```

### Periodic Model Retraining

```python
@app.function(
    schedule=modal.Period(weeks=1),
    gpu="A100",
    timeout=14400,  # 4 hours
    volumes={"/data": training_volume},
)
def weekly_retrain():
    train_model()
    training_volume.commit()
```

### Health Check

```python
@app.function(schedule=modal.Period(minutes=5))
def health_check():
    response = requests.get("https://my-service.modal.run/health")
    if response.status_code != 200:
        send_alert(f"Service unhealthy: {response.status_code}")
```
