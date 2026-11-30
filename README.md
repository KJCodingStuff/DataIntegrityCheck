
# 🛡️ DataSemanticGuard

### Catch Silent Data Corruption Before It Reaches Production

[![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-TBD-lightgrey)](#license)

**DataSemanticGuard** is a lightweight GitHub Action that acts as a tripwire for your data, detecting silent corruption, semantic inconsistencies, and unexpected changes before they become downstream failures.

Traditional data validation checks whether data is structurally correct. DataSemanticGuard goes a step further by helping identify whether data still makes sense.

For example:
- A currency value unexpectedly changes from USD to JPY.
- Temperature readings switch from Celsius to Fahrenheit.
- Numeric distributions change unexpectedly.
- Previously valid datasets develop suspicious patterns.

The goal is simple: **Protect data integrity through automated semantic validation.**

---

## ✨ Key Features

- **Semantic Data Validation:** Detect unexpected changes in the meaning and distribution of data.
- **Currency Corruption Detection:** Identify suspicious currency unit transformations.
- **Temperature Unit Detection:** Detect unexpected Celsius-to-Fahrenheit changes.
- **Distribution Analysis:** Check numeric data against established baseline statistics.
- **Confidence-Based Detection:** Configure confidence thresholds for anomaly detection.
- **Baseline Management:** Maintain historical baseline statistics for comparisons.
- **Automated Reporting:** Generate structured JSON reports containing detection results.
- **GitHub Actions Integration:** Run validation automatically on pushes, pull requests, and scheduled workflows.
- **CI/CD Integration:** Make data validation part of your development pipeline.
- **Visualization Support:** Publish and review data quality results through the repository's visualization setup.

---

## 🧠 How It Works

DataSemanticGuard compares incoming datasets against established baseline information to identify potentially unexpected changes.

### Validation Workflow

1. **Data Input:** A dataset is supplied in CSV or JSON format.
2. **Baseline Comparison:** The dataset is evaluated against its baseline statistics.
3. **Semantic Validation:** Configured checks look for suspicious transformations and distribution changes.
4. **Confidence Evaluation:** Detection results are evaluated against the configured confidence threshold.
5. **Report Generation:** Results are saved as structured JSON reports.
6. **CI/CD Decision:** Failed validation checks can cause the GitHub Actions workflow to fail.

### Architecture

```mermaid
flowchart TD
    A["Incoming Dataset"] --> B["DataSemanticGuard"]
    B --> C["Load Baseline"]
    C --> D["Semantic Validation"]
    D --> E["Anomaly Detection"]
    E --> F["Confidence Evaluation"]
    F --> G["Generate JSON Report"]
    G --> H{"Validation Passed?"}
    H -->|Yes| I["CI Pipeline Continues"]
    H -->|No| J["Flag Data Corruption"]
    J --> K["GitHub Actions Failure"]
```

---

## 🚀 Getting Started

### Prerequisites

- A GitHub repository.
- GitHub Actions enabled.
- Node.js 20 (used by the example workflow).
- Dataset files in CSV or JSON format.
- Appropriate repository permissions for automated baseline and report commits.

### 1. Clone the Repository

```bash
git clone https://github.com/KJCodingStuff/DataSemanticGuard.git

cd DataSemanticGuard
```

### 2. Repository Structure

```text
DataSemanticGuard/
│
├── .github/
│   └── actions/
│       └── data-semantic-guard/
│
├── data/
│   ├── raw/
│   ├── baseline/
│   └── report/
│
├── visualization/
│
├── example-workflow.yml
│
└── README.md
```

- `data/raw/` - Input datasets to validate.
- `data/baseline/` - Baseline statistics used for comparisons.
- `data/report/` - Generated data validation and corruption reports.
- `.github/actions/data-semantic-guard/` - Local GitHub Action implementation.
- `visualization/` - Visualization resources for reviewing results.

---

## ⚙️ Usage

DataSemanticGuard can be integrated directly into your GitHub Actions workflow.

### Example: Currency Corruption Detection

```yaml
- name: Check for currency unit corruption
  uses: ./.github/actions/data-semantic-guard
  with:
    file_type: csv
    file_path: data/raw/transactions.csv
    comparison_type: currency_usd_to_jpy
    numeric_column: amount
    confidence_threshold: 90
    baseline_file: data/baseline/transactions-baseline.json
```

This example checks whether a numeric column contains suspicious changes consistent with a USD-to-JPY currency transformation.

### Example: Temperature Validation

```yaml
- name: Check temperature data
  uses: ./.github/actions/data-semantic-guard
  with:
    file_type: json
    file_path: data/raw/weather_data.json
    comparison_type: temperature_c_to_f
    numeric_column: temperature
    baseline_file: data/baseline/weather-baseline.json
```

### Example: Generic Numeric Distribution Check

```yaml
- name: Check metric distributions
  uses: ./.github/actions/data-semantic-guard
  with:
    file_type: json
    file_path: data/raw/metrics.json
    comparison_type: custom_numeric_distribution
    numeric_column: metric_value
    confidence_threshold: 85
    baseline_file: data/baseline/metrics-baseline.json
```

---

## 🔧 Configuration

The example workflow uses the following inputs:

| Input | Description | Example |
|---|---|---|
| `file_type` | Dataset format | `csv`, `json` |
| `file_path` | Path to the dataset | `data/raw/transactions.csv` |
| `comparison_type` | Validation strategy | `currency_usd_to_jpy` |
| `numeric_column` | Numeric column to validate | `amount` |
| `confidence_threshold` | Confidence threshold | `90` |
| `baseline_file` | Baseline JSON file path | `data/baseline/baseline.json` |

The available comparison examples include:

| Comparison Type | Purpose |
|---|---|
| `currency_usd_to_jpy` | Detect suspicious USD-to-JPY transformations |
| `temperature_c_to_f` | Detect suspicious Celsius-to-Fahrenheit transformations |
| `custom_numeric_distribution` | Validate numeric distribution changes |

---

## 🔄 Automated GitHub Actions Workflow

The repository includes an example workflow in:

`example-workflow.yml`

It demonstrates how to automate data validation using GitHub Actions.

The workflow supports:

- Push events on `main` and `develop`.
- Pull requests targeting `main`.
- Daily scheduled validation at 02:00 UTC.
- Manual execution through `workflow_dispatch`.

### Automated Capabilities

- Executes semantic validation checks.
- Generates or updates baseline files.
- Saves JSON corruption reports.
- Commits generated baselines and reports.
- Uploads reports as GitHub Actions artifacts.
- Publishes validation summaries in the GitHub Actions interface.
- Fails the workflow when reports indicate failed validation.

### GitHub Actions Permissions

The example workflow requires:

```yaml
permissions:
  contents: write
  actions: read
```

These permissions allow the workflow to commit generated files and access the relevant Actions functionality.

**Note:** Review the permissions and auto-commit behavior before using the example in a production repository.

---

## 📊 Reports and Monitoring

DataSemanticGuard generates JSON reports containing validation results.

Reports are stored in:

```text
data/report/
```

The example workflow reads report metadata, including:

- Validation status.
- Confidence score.
- Detected anomalies.

Example report summary:

```text
Data Semantic Guard Results

Report: transactions-report.json

Status: FAILED
Confidence: 95%

Detected Anomalies:
- Suspicious currency transformation detected.

Summary:
- Reports generated: 1
- High confidence detections: 1
```

The exact report structure depends on the Action implementation.

---

## 🎯 Use Cases

### Financial Data Pipelines
Detect unexpected currency transformations and suspicious financial data changes.

### IoT and Sensor Data
Identify unexpected changes in measurement units and numeric distributions.

### Machine Learning Pipelines
Monitor incoming datasets for unexpected distribution changes before model training or inference.

### Data Engineering
Integrate semantic validation into ETL and ELT pipelines.

### CI/CD Data Validation
Prevent unexpected data changes from silently passing through automated workflows.

---

## 🛠️ Technology

The example workflow uses:

- **GitHub Actions** - Workflow orchestration and automation.
- **Node.js 20** - Runtime setup in the example workflow.
- **CSV and JSON** - Example supported input formats.
- **JSON** - Baseline and validation report storage.
- **GitHub Artifacts** - Report and baseline downloads.

---

## 🗺️ Project Roadmap

Potential future improvements:

- [ ] Expand semantic validation strategies.
- [ ] Support additional dataset formats.
- [ ] Improve anomaly detection and confidence scoring.
- [ ] Add configurable data quality policies.
- [ ] Improve historical data comparison.
- [ ] Expand visualization and reporting capabilities.
- [ ] Add more CI/CD integrations.

---

## 🤝 Contributing

Contributions, feature requests, and bug reports are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature-name
```

3. Make your changes.
4. Commit your changes.

```bash
git commit -m "feat: add your feature"
```

5. Push your branch.

```bash
git push origin feature/your-feature-name
```

6. Open a Pull Request.

---

## 📄 License

A license has not been identified in the repository. Please check the repository for licensing information before distributing or reusing this project.

---

## 👨‍💻 Author

**KJCodingStuff**

GitHub: https://github.com/KJCodingStuff

## ⭐ Support

If you find DataSemanticGuard useful, consider giving the repository a star!

**DataSemanticGuard — Because valid-looking data isn't always valid data.**
