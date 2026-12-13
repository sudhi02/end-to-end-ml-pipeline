# End-to-End Machine Learning Pipeline

A reproducible, testable customer-churn prediction project built with Python and scikit-learn. It demonstrates the complete classical ML lifecycle: deterministic data generation, validation, preprocessing, training, evaluation, model persistence, and batch prediction.

> **Portfolio project 01/10 — AI with Sudhi**

## What this project demonstrates

- Reproducible data generation and train/test splitting
- Leakage-safe preprocessing with scikit-learn Pipelines and ColumnTransformer
- Logistic Regression baseline with class-imbalance handling
- Evaluation using precision, recall, F1, ROC-AUC and a confusion matrix
- Persisted model artifacts and metadata
- Command-line training and prediction workflows
- Unit tests and continuous integration

## Quick start

Requires Python 3.10 or newer.

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

Generate data and train:

```bash
python -m churn_ml.cli train --output-dir artifacts
```

Predict using the saved model:

```bash
python -m churn_ml.cli predict --model artifacts/model.joblib --input data/sample_customers.csv --output artifacts/predictions.csv
```

Run tests:

```bash
pytest
```

## Project structure

```text
.
├── .github/workflows/ci.yml
├── configs/default.yaml
├── data/                  # generated locally; not committed
├── artifacts/             # trained models and reports; not committed
├── src/churn_ml/
│   ├── cli.py
│   ├── config.py
│   ├── data.py
│   ├── evaluation.py
│   ├── pipeline.py
│   └── training.py
├── tests/
├── .gitignore
├── pyproject.toml
└── requirements.txt
```

## Data

The project generates a deterministic synthetic customer dataset. It is designed for engineering practice and **is not real customer data**. The generated target is based on a transparent synthetic relationship, so metrics are useful for validating the pipeline—not for making business claims.

## Configuration

Training settings live in `configs/default.yaml`. The CLI accepts an alternate config path with `--config`.

## Reproducibility and leakage prevention

All learned preprocessing is fitted only on the training split because it is encapsulated in the estimator Pipeline. The split is stratified and seeded. The test set is held out until final evaluation.

## Responsible use

This example is educational. Do not use the model for consequential decisions about real customers without representative data, privacy/security review, fairness analysis, calibration, monitoring, and human oversight.

## Roadmap

- [x] Reproducible synthetic dataset
- [x] Training and evaluation pipeline
- [x] Model persistence and prediction CLI
- [x] Automated tests and CI
- [ ] Experiment tracking
- [ ] Data and model drift monitoring
- [ ] Calibration and threshold selection

## License

MIT
