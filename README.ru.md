<p align="center">
  <a href="https://github.com/Animus-OSC"><img src="assets/luka-sdk.webp" width="100%" alt="ANIMUS OSC · Luka SDK — Воспроизводимые эксперименты на Python" /></a>
</p>

<p align="center">
  <a href="#быстрый-старт">Быстрый старт</a> &nbsp;·&nbsp;
  <a href="#примеры">Примеры</a> &nbsp;·&nbsp;
  <a href="docs/ARCHITECTURE.md">Архитектура</a>
  <br />
  <a href="README.md" lang="en">English</a> &nbsp;·&nbsp;
  <strong>Русский</strong> &nbsp;·&nbsp;
  <a href="README.ka.md" lang="ka">ქართული</a>
</p>

**Luka SDK — типизированный клиент на Python для Animus DataPilot.** Для каждого запуска обучения можно зафиксировать версию данных, коммит Git и параметры модели. Если результаты двух запусков различаются, сравните исходные данные, метрики и сохранённые модели.

Для работы в среде обучения и конвейерах CI клиенту достаточно стандартной библиотеки Python. Шлюз DataPilot проверяет права доступа и передаёт задачу в среду исполнения.

## Быстрый старт

Для примеров понадобятся **SDK 1.2.x** и **Python 3.10–3.14**. Активируйте виртуальное окружение и установите пакет из репозитория.

```bash
git clone https://github.com/Animus-OSC/luka-sdk.git
cd luka-sdk
python -m pip install ./python
```

Для установки с [PyPI](https://pypi.org/project/animus-datalab/) выполните `python -m pip install animus-datalab`. В версии `1.0.0` ещё нет всех методов API 1.2, которые используются ниже.

Укажите адрес шлюза DataPilot в `ANIMUS_GATEWAY_URL`. Если нужна авторизация, передайте токен в `ANIMUS_AUTH_TOKEN`. Этот запрос читает до пяти записей о запусках.

```python
from animus_sdk import AnimusClient

client = AnimusClient.from_env()
runs = client.experiments.list_runs(limit=5)
print(runs)
```

## Компоненты SDK

| Компонент | Назначение |
| :--- | :--- |
| **[AnimusClient](python/src/animus_sdk/client.py)** | Объединяет работу с данными и экспериментами в одном клиенте с общими настройками подключения. |
| **[DatasetRegistryClient](python/src/animus_sdk/datasets.py)** | Регистрирует наборы данных и передаёт файлы по частям через API Dataset Registry 0.2.x. |
| **[ExperimentsClient](python/src/animus_sdk/experiments.py)** | Создаёт запуски, запрашивает выполнение в рамках проекта и получает метрики и артефакты через API Experiments 0.3.x. |
| **[RunTelemetryLogger](python/src/animus_sdk/telemetry.py)** | Отправляет метрики, статусы и сведения о ходе обучения в фоновом режиме. Размер очереди ограничен. |
| **[AnimusAPIError](python/src/animus_sdk/errors.py)** | Содержит статус ответа, код ошибки, идентификатор запроса и признак возможности повтора. |

Пакет содержит маркер `py.typed` для статической проверки типов. Сервер определяет [контракты API](docs/COMPATIBILITY.md) и проверяет права доступа. Клиент отправляет запрос на запуск, а обучение выполняется на платформе.

## Примеры

Примеры показывают, как отслеживать эксперимент по классификации галактик. Используйте объект `client` из раздела «Быстрый старт». Перед отправкой запросов подставьте свои идентификаторы и пути к файлам. Пример с телеметрией выполняется внутри процесса обучения.

<details>
<summary><strong>Создать проект, набор данных и эксперимент</strong></summary>

Зарегистрируйте проект обзора неба, набор снимков и эксперимент для базовой модели. Один и тот же ключ идемпотентности используйте только для повтора той же операции.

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
<summary><strong>Загрузить версию набора данных</strong></summary>

SDK читает архив с диска по частям. Сохраните идентификатор новой версии для запуска обучения. Если правило проверки качества не задано, опустите `quality_rule_id`.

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
<summary><strong>Создать запуск и передать его на выполнение</strong></summary>

Сначала зафиксируйте параметры и версию данных. Затем запросите выполнение в выбранном проекте. В новых интеграциях используйте `dispatch_run()`. Метод `execute_run()` сохранён для обратной совместимости.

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
<summary><strong>Записать метрики во время обучения</strong></summary>

Задайте `RUN_ID` в среде обучения. В `percent` передавайте долю выполненной работы от `0.0` до `1.0`. Доставка телеметрии не гарантирована. После закрытия очереди проверьте в `stats` количество отправок, повторов, пропусков и ошибок.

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
<summary><strong>Загрузить модель и проверить её при скачивании</strong></summary>

Клиент передаёт файл модели по частям.

```python
client.experiments.upload_run_artifact(
    run_id="run-id",
    kind="model",
    file_path="galaxy.safetensors",
    metadata={"format": "safetensors"},
)
```

Перед скачиванием укажите ожидаемую контрольную сумму из доверенного источника в `MODEL_SHA256`. В этом примере размер файла ограничен 8 ГиБ. SDK заменит целевой файл атомарно только после успешной проверки.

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
<summary><strong>Отправить подписанный отчёт CI</strong></summary>

Передайте `ANIMUS_CI_WEBHOOK_SECRET` при запуске и замените данные примера сведениями о сборке. SDK подписывает JSON в канонической форме и отклоняет `NaN` и бесконечные значения.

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
<summary><strong>Обработать ошибку API</strong></summary>

По идентификатору запроса можно найти причину сбоя. Перед повтором проверьте, что повторное выполнение операции безопасно, даже если у ошибки выставлен признак `retryable`.

```python
from animus_sdk import AnimusAPIError

try:
    run = client.experiments.get_run(run_id="run-id")
except AnimusAPIError as exc:
    print(exc.status, exc.code, exc.request_id, exc.retryable)
    raise
```

</details>

## Настройка

| Переменная | Назначение |
| :--- | :--- |
| `ANIMUS_GATEWAY_URL` | Адрес шлюза DataPilot. По умолчанию `http://localhost:8080`. |
| `ANIMUS_AUTH_TOKEN` | Токен доступа SDK для авторизации по схеме Bearer. |
| `ANIMUS_CI_WEBHOOK_SECRET` | Секрет для подписи отчётов и вебхуков CI. |
| `RUN_ID` | Идентификатор запуска для `RunTelemetryLogger.from_env()`. |
| `DATAPILOT_URL`, `TOKEN` | В среде обучения переопределяют адрес шлюза и токен доступа для телеметрии. |

Передавайте учётные данные во время выполнения. Не храните их в коде, ноутбуках и образах контейнеров. Об уязвимостях сообщайте [конфиденциально](SECURITY.md).

## Разработка

Из корня репозитория установите инструменты разработки и запустите проверки.

```bash
python -m pip install -e "python[dev]"
cd python
python -m ruff check src tests
python -m mypy src/animus_sdk
python -m pytest
```

Тесты проверяют клиент локально. Для работы с API нужен настроенный шлюз. Полный перечень проверок приведён в [руководстве для разработчиков](CONTRIBUTING.md) и [инструкции по выпуску версий](RELEASING.md).

---

<p align="center">
  <a href="https://github.com/Animus-OSC/argus-connection">Argus</a> &nbsp;·&nbsp; <a href="https://github.com/Animus-OSC/argus-sdk">Argus SDK</a> &nbsp;·&nbsp; <strong>Luka SDK</strong>
  <br />
  <sub><a href="https://github.com/Animus-OSC">ANIMUS OSC</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">История версий</a> &nbsp;·&nbsp; <a href="SECURITY.md">Безопасность</a> &nbsp;·&nbsp; <a href="LICENSE">Лицензия · Apache-2.0</a></sub>
</p>
