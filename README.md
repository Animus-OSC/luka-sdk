<p align="center">
  <a href="https://github.com/Animus-OSC"><img src="assets/luka-sdk.webp" width="100%" alt="ANIMUS OSC · Luka SDK — Reproducible ML in Python" /></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#examples">Examples</a> &nbsp;·&nbsp;
  <a href="docs/ARCHITECTURE.md">Architecture</a>
  <br />
  <strong>English</strong> &nbsp;·&nbsp;
  <a href="README.ru.md" lang="ru">Русский</a> &nbsp;·&nbsp;
  <a href="README.ka.md" lang="ka">ქართული</a>
</p>

**Luka SDK is the typed Python client for Animus DataPilot.** Link a training run to a dataset version, a Git commit and a set of parameters. When two models give different results, you can compare their inputs, metrics and saved artifacts.

The SDK runs in Python training jobs and CI pipelines with no third-party runtime dependencies. Your DataPilot gateway controls access and dispatches work to the execution environment.

## Quick start

The examples use **SDK 1.2.x** and **Python 3.10–3.14**. Install from this repository in a virtual environment.

```bash
git clone https://github.com/Animus-OSC/luka-sdk.git
cd luka-sdk
python -m pip install ./python
```

To install the [PyPI release](https://pypi.org/project/animus-datalab/), run `python -m pip install animus-datalab`. Version `1.0.0` predates the 1.2 API used below.

Set `ANIMUS_GATEWAY_URL` to your DataPilot gateway and supply `ANIMUS_AUTH_TOKEN` if required. This read-only request lists up to five runs.

```python
from animus_sdk import AnimusClient

client = AnimusClient.from_env()
runs = client.experiments.list_runs(limit=5)
print(runs)
```

## Python interfaces

| Component | What it does |
| :--- | :--- |
| **[AnimusClient](python/src/animus_sdk/client.py)** | Provides one entry point for datasets and experiments, with shared connection settings. |
| **[DatasetRegistryClient](python/src/animus_sdk/datasets.py)** | Registers datasets and streams versioned files through the Dataset Registry 0.2.x API. |
| **[ExperimentsClient](python/src/animus_sdk/experiments.py)** | Creates runs, requests execution within a project and retrieves metrics and artifacts through the Experiments 0.3.x API. |
| **[RunTelemetryLogger](python/src/animus_sdk/telemetry.py)** | Sends metrics, progress and status updates from a bounded background queue. |
| **[AnimusAPIError](python/src/animus_sdk/errors.py)** | Exposes the response status, error code, request ID and retry guidance. |

The package ships with `py.typed` for type checkers. The server defines the [API contracts](docs/COMPATIBILITY.md) and enforces access policies. The client only requests execution. Training runs on the platform.

## Examples

These examples follow a galaxy classification experiment. They use `client` from the quick start. Substitute your own IDs and file paths before sending requests. The telemetry example runs inside the training job.

<details>
<summary><strong>Register a project, dataset and experiment</strong></summary>

Create a project for the survey, a dataset for the images and an experiment for the baseline model. Reuse an idempotency key only when retrying the same operation.

```python
project = client.datasets.create_project(
    name="sky-survey",
    idempotency_key="sky-survey-v1",
)
dataset = client.datasets.create_dataset(
    name="galaxy-images",
    metadata={"source": "survey"},
    idempotency_key="galaxy-images-v1",
)
experiment = client.experiments.create_experiment(
    name="spiral-classifier",
    metadata={"model": "baseline"},
)
```

</details>

<details>
<summary><strong>Upload a dataset version</strong></summary>

The SDK streams the archive from disk. Use the returned version ID when creating a run. Omit `quality_rule_id` if you do not use a quality rule.

```python
version = client.datasets.upload_dataset_version(
    dataset_id="dataset-id",
    file_path="train.zip",
    metadata={"split": "train"},
    quality_rule_id="quality-rule-id",
    idempotency_key="galaxy-images-train-v1",
)
```

</details>

<details>
<summary><strong>Create and dispatch a run</strong></summary>

First record the inputs. Then request execution for that run in a specific project. Use `dispatch_run()` for new integrations. `execute_run()` remains available for legacy clients.

```python
run = client.experiments.create_run(
    experiment_id="experiment-id",
    dataset_version_id="dataset-version-id",
    status="pending",
    params={"learning_rate": 0.001},
)

run_id = str(run["run_id"])
client.experiments.dispatch_run(
    project_id="project-id",
    run_id=run_id,
    idempotency_key=f"dispatch-{run_id}",
)
```

</details>

<details>
<summary><strong>Record metrics during training</strong></summary>

Set `RUN_ID` in the training environment. Set `percent` to a fraction between `0.0` and `1.0`. Delivery is best effort. Check `stats` after closing the queue to see how many events were sent, retried, dropped or failed.

```python
from animus_sdk import RunTelemetryLogger

with RunTelemetryLogger.from_env(timeout_seconds=2.0) as log:
    log.log_status(status="starting")
    for step, loss in enumerate([0.72, 0.51, 0.38], start=1):
        log.log_metric(step=step, name="loss", value=loss)
        log.log_progress(step=step, total_steps=3, percent=step / 3)
    log.log_status(status="finished")

print(log.stats)
```

</details>

<details>
<summary><strong>Upload and verify a model artifact</strong></summary>

The client streams model files from disk.

```python
client.experiments.upload_run_artifact(
    run_id="run-id",
    kind="model",
    file_path="galaxy.safetensors",
    metadata={"format": "safetensors"},
)
```

For the download, set `MODEL_SHA256` to the expected digest from a trusted source. This example limits the file to 8 GiB. The SDK replaces the destination atomically only after the configured checks pass.

```python
import os

artifact = client.experiments.download_run_artifact(
    run_id="run-id",
    artifact_id="artifact-id",
    dest_path="verified.safetensors",
    max_bytes=8 * 1024**3,
    expected_sha256=os.environ["MODEL_SHA256"],
)
```

</details>

<details>
<summary><strong>Submit a signed CI report</strong></summary>

Supply `ANIMUS_CI_WEBHOOK_SECRET` at runtime and replace the example values with build metadata. The SDK signs the canonical JSON payload and rejects `NaN` and infinity.

```python
client.experiments.post_ci_report(
    payload={
        "image_digest": "sha256:" + "a" * 64,
        "repo": "registry.example.com/observatory/train",
        "commit_sha": "b" * 40,
        "pipeline_id": "build-123",
        "provider": "github_actions",
    }
)
```

</details>

<details>
<summary><strong>Handle an API error</strong></summary>

Use the request ID to trace a failure. A retryable response still requires an operation that is safe to repeat.

```python
from animus_sdk import AnimusAPIError

try:
    run = client.experiments.get_run(run_id="run-id")
except AnimusAPIError as exc:
    print(exc.status, exc.code, exc.request_id, exc.retryable)
    raise
```

</details>

## Configuration

| Variable | Purpose |
| :--- | :--- |
| `ANIMUS_GATEWAY_URL` | DataPilot gateway URL. Defaults to `http://localhost:8080`. |
| `ANIMUS_AUTH_TOKEN` | Bearer token for the SDK. |
| `ANIMUS_CI_WEBHOOK_SECRET` | Signing secret for CI reports and webhooks. |
| `RUN_ID` | Run identifier required by `RunTelemetryLogger.from_env()`. |
| `DATAPILOT_URL`, `TOKEN` | Training jobs can override the gateway and bearer token for telemetry. |

Inject credentials at runtime. Keep them out of source files, notebooks and container images. Use the [private reporting process](SECURITY.md) for security issues.

## Development

From the repository root, install the development tools and run the checks.

```bash
python -m pip install -e "python[dev]"
cd python
python -m ruff check src tests
python -m mypy src/animus_sdk
python -m pytest
```

The tests exercise the client locally. Live requests require a configured gateway. See the [contribution guide](CONTRIBUTING.md) and [release process](RELEASING.md) for the full checks.

---

<p align="center">
  <a href="https://github.com/Animus-OSC/argus-connection">Argus</a> &nbsp;·&nbsp; <a href="https://github.com/Animus-OSC/argus-sdk">Argus SDK</a> &nbsp;·&nbsp; <strong>Luka SDK</strong>
  <br />
  <sub><a href="https://github.com/Animus-OSC">ANIMUS OSC</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp; <a href="SECURITY.md">Security</a> &nbsp;·&nbsp; <a href="LICENSE">License · Apache-2.0</a></sub>
</p>
