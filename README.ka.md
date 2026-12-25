<p align="center">
  <a href="https://github.com/Animus-OSC"><img src="assets/luka-sdk.webp" width="100%" alt="ANIMUS OSC · Luka SDK — მანქანური სწავლების გამეორებადი ექსპერიმენტები Python-ში" /></a>
</p>

<p align="center">
  <a href="#დაწყება">დაწყება</a> &nbsp;·&nbsp;
  <a href="#მაგალითები">მაგალითები</a> &nbsp;·&nbsp;
  <a href="docs/ARCHITECTURE.md">არქიტექტურა</a>
  <br />
  <a href="README.md" lang="en">English</a> &nbsp;·&nbsp;
  <a href="README.ru.md" lang="ru">Русский</a> &nbsp;·&nbsp;
  <strong>ქართული</strong>
</p>

**Luka SDK არის Animus DataPilot-ის კლიენტი Python-ისთვის ტიპების ანოტაციებით.** მოდელის სწავლების ყოველი გაშვებისას შეგიძლიათ აღრიცხოთ მონაცემთა ვერსია, Git-ის კომიტი და პარამეტრები. თუ ორი გაშვების შედეგები განსხვავდება, შეადარეთ საწყისი მონაცემები, მეტრიკები და შენახული მოდელები.

კლიენტი მუშაობს როგორც მოდელის სწავლებისას, ისე უწყვეტი ინტეგრაციის (CI) პროცესში. მუშაობისთვის მას გარე პაკეტები არ სჭირდება. DataPilot-ის კარიბჭე ამოწმებს წვდომის უფლებებს და დავალებას შესასრულებლად გადასცემს პლატფორმას.

## დაწყება

მაგალითებისთვის გამოიყენეთ **SDK 1.2.x** და **Python 3.10–3.14**. გაააქტიურეთ ვირტუალური გარემო და დააყენეთ პაკეტი რეპოზიტორიიდან.

```bash
git clone https://github.com/Animus-OSC/luka-sdk.git
cd luka-sdk
python -m pip install ./python
```

[PyPI-დან](https://pypi.org/project/animus-datalab/) დასაყენებლად გაუშვით `python -m pip install animus-datalab`. ვერსია `1.0.0` არ შეიცავს ქვემოთ გამოყენებული API 1.2-ის ყველა მეთოდს.

მიუთითეთ DataPilot-ის კარიბჭის მისამართი ცვლადში `ANIMUS_GATEWAY_URL`. თუ საჭიროა ავტორიზაცია, გამოიყენეთ `ANIMUS_AUTH_TOKEN`. ეს მოთხოვნა აბრუნებს მაქსიმუმ ხუთ ჩანაწერს გაშვებების შესახებ და მონაცემებს არ ცვლის.

```python
from animus_sdk import AnimusClient

client = AnimusClient.from_env()
runs = client.experiments.list_runs(limit=5)
print(runs)
```

## SDK-ის კომპონენტები

| კომპონენტი | დანიშნულება |
| :--- | :--- |
| **[AnimusClient](python/src/animus_sdk/client.py)** | მონაცემებსა და ექსპერიმენტებზე სამუშაოდ იყენებს ერთ კლიენტს და კავშირის საერთო პარამეტრებს. |
| **[DatasetRegistryClient](python/src/animus_sdk/datasets.py)** | არეგისტრირებს მონაცემთა ნაკრებებს და ფაილებს ნაწილებად გადასცემს Dataset Registry 0.2.x API-ის მეშვეობით. |
| **[ExperimentsClient](python/src/animus_sdk/experiments.py)** | ქმნის გაშვების ჩანაწერს, ითხოვს დავალების შესრულებას პროექტის ფარგლებში და იღებს მეტრიკებსა და არტეფაქტებს Experiments 0.3.x API-ის მეშვეობით. |
| **[RunTelemetryLogger](python/src/animus_sdk/telemetry.py)** | შეზღუდული ზომის რიგიდან ფონურ რეჟიმში აგზავნის მეტრიკებსა და ინფორმაციას სწავლების მიმდინარეობისა და სტატუსის შესახებ. |
| **[AnimusAPIError](python/src/animus_sdk/errors.py)** | შეიცავს პასუხის სტატუსს, შეცდომის კოდს, მოთხოვნის იდენტიფიკატორს და ინფორმაციას მოთხოვნის გამეორების შესაძლებლობაზე. |

პაკეტი შეიცავს `py.typed` მარკერს ტიპების სტატიკური შემოწმებისთვის. სერვერი განსაზღვრავს [API-ის წესებს](docs/COMPATIBILITY.md) და ამოწმებს წვდომის უფლებებს. კლიენტი აგზავნის გაშვების მოთხოვნას, ხოლო მოდელის სწავლება პლატფორმაზე მიმდინარეობს.

## მაგალითები

მაგალითებში ნაჩვენებია, როგორ ვადევნოთ თვალი გალაქტიკების კლასიფიკაციის ექსპერიმენტს. გამოიყენეთ `client` ობიექტი პირველი მაგალითიდან. მოთხოვნის გაგზავნამდე ჩასვით თქვენი იდენტიფიკატორები და მიუთითეთ ფაილების მდებარეობა. ტელემეტრიის მაგალითი უშუალოდ სწავლების პროცესში სრულდება.

<details>
<summary><strong>პროექტის, მონაცემთა ნაკრებისა და ექსპერიმენტის შექმნა</strong></summary>

შექმენით ცის კვლევის პროექტი, სურათების ნაკრები და ექსპერიმენტი საბაზისო მოდელისთვის. იდემპოტენტურობის იგივე გასაღები მხოლოდ იმავე ოპერაციის გამეორებისას გამოიყენეთ.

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
<summary><strong>მონაცემთა ნაკრების ვერსიის ატვირთვა</strong></summary>

SDK არქივს დისკიდან ნაწილებად კითხულობს. შეინახეთ ახალი ვერსიის იდენტიფიკატორი სწავლების დასაწყებად. თუ ხარისხის შემოწმების წესს არ იყენებთ, გამოტოვეთ `quality_rule_id`.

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
<summary><strong>გაშვების რეგისტრაცია და შესრულების მოთხოვნა</strong></summary>

ჯერ მიუთითეთ მონაცემთა ვერსია და პარამეტრები. შემდეგ მოითხოვეთ დავალების შესრულება შერჩეულ პროექტში. ახალი ინტეგრაციებისთვის გამოიყენეთ `dispatch_run()`. მეთოდი `execute_run()` შენარჩუნებულია ძველ ვერსიებთან თავსებადობისთვის.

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
<summary><strong>მეტრიკების ჩაწერა სწავლებისას</strong></summary>

სწავლების გარემოში მიუთითეთ `RUN_ID`. პარამეტრს `percent` გადაეცით შესრულებული სამუშაოს წილი `0.0`-დან `1.0`-მდე. შეტყობინებების მიწოდება გარანტირებული არ არის. რიგის დახურვის შემდეგ `stats`-ში შეამოწმეთ გაგზავნის, გამეორებისა და შეცდომების რაოდენობა.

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
<summary><strong>მოდელის ატვირთვა და ჩამოტვირთული ფაილის შემოწმება</strong></summary>

კლიენტი მოდელის ფაილს ნაწილებად აგზავნის.

```python
client.experiments.upload_run_artifact(
    run_id="run-id",
    kind="model",
    file_path="galaxy.safetensors",
    metadata={"format": "safetensors"},
)
```

ჩამოტვირთვამდე `MODEL_SHA256` ცვლადში მიუთითეთ სანდო წყაროდან მიღებული საკონტროლო ჯამი. მაგალითში ფაილის მაქსიმალური ზომაა 8 GiB. SDK დანიშნულების ფაილს ერთ ოპერაციაში ცვლის მხოლოდ შემოწმების წარმატებით დასრულების შემდეგ.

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
<summary><strong>ხელმოწერილი CI ანგარიშის გაგზავნა</strong></summary>

გაშვებისას მიუთითეთ `ANIMUS_CI_WEBHOOK_SECRET` და მაგალითში მოცემული მნიშვნელობები თქვენი აგების მონაცემებით შეცვალეთ. SDK ხელს აწერს JSON-ის კანონიკურ ფორმას და უარყოფს `NaN`-სა და უსასრულო მნიშვნელობებს.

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
<summary><strong>API-ის შეცდომის დამუშავება</strong></summary>

მოთხოვნის იდენტიფიკატორით შეგიძლიათ შეცდომის მიზეზის მოძიება. ხელახლა გაგზავნამდე დარწმუნდით, რომ ოპერაციის გამეორება უსაფრთხოა, მაშინაც კი, როცა `retryable` ჭეშმარიტია.

```python
from animus_sdk import AnimusAPIError

try:
    run = client.experiments.get_run(run_id="run-id")
except AnimusAPIError as exc:
    print(exc.status, exc.code, exc.request_id, exc.retryable)
    raise
```

</details>

## კონფიგურაცია

| ცვლადი | დანიშნულება |
| :--- | :--- |
| `ANIMUS_GATEWAY_URL` | DataPilot-ის კარიბჭის მისამართი. ნაგულისხმევი მნიშვნელობაა `http://localhost:8080`. |
| `ANIMUS_AUTH_TOKEN` | SDK-ის წვდომის ტოკენი Bearer ავტორიზაციისთვის. |
| `ANIMUS_CI_WEBHOOK_SECRET` | საიდუმლო გასაღები CI ანგარიშებისა და ვებჰუკების ხელმოსაწერად. |
| `RUN_ID` | გაშვების იდენტიფიკატორი, რომელიც სჭირდება `RunTelemetryLogger.from_env()` მეთოდს. |
| `DATAPILOT_URL`, `TOKEN` | სწავლების გარემოში ტელემეტრიისთვის ცალკე განსაზღვრავს კარიბჭის მისამართსა და ტოკენს. |

წვდომის მონაცემები პროგრამას გაშვებისას გადაეცით. ნუ შეინახავთ მათ კოდში, ინტერაქტიულ ბლოკნოტებში ან კონტეინერის იმიჯებში. უსაფრთხოების ხარვეზის შესახებ გუნდს [კონფიდენციალურად აცნობეთ](SECURITY.md).

## შემუშავება

რეპოზიტორიის ძირითადი საქაღალდიდან დააყენეთ სამუშაო ინსტრუმენტები და გაუშვით შემოწმებები.

```bash
python -m pip install -e "python[dev]"
cd python
python -m ruff check src tests
python -m mypy src/animus_sdk
python -m pytest
```

ტესტები კლიენტს ადგილობრივად ამოწმებს. API-სთან სამუშაოდ საჭიროა გამართული კარიბჭე. შემოწმებების სრული სია იხილეთ [მონაწილეობის გზამკვლევსა](CONTRIBUTING.md) და [ვერსიის გამოშვების ინსტრუქციაში](RELEASING.md).

---

<p align="center">
  <a href="https://github.com/Animus-OSC/argus-connection">Argus</a> &nbsp;·&nbsp; <a href="https://github.com/Animus-OSC/argus-sdk">Argus SDK</a> &nbsp;·&nbsp; <strong>Luka SDK</strong>
  <br />
  <sub><a href="https://github.com/Animus-OSC">ANIMUS OSC</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">ვერსიების ისტორია</a> &nbsp;·&nbsp; <a href="SECURITY.md">უსაფრთხოება</a> &nbsp;·&nbsp; <a href="LICENSE">ლიცენზია · Apache-2.0</a></sub>
</p>
