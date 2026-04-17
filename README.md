# Lab 2: Automated Training and Metric Reporting Using GitHub Actions

This repository is set up for a CI-driven machine learning workflow using GitHub Actions.
Each experiment is created by manually editing `train.py`, committing the change, and
pushing it to GitHub.

## Project Structure

```text
lab2/
├── .github/workflows/train-model.yml
├── data/
├── outputs/
├── requirements.txt
├── train.py
└── analysis_answers.md
```

## What the Training Script Does

`train.py` will:

1. Load the Wine Quality dataset
2. Apply preprocessing and feature selection
3. Train a regression model
4. Compute MSE and R2 Score
5. Save the trained model to `outputs/trained_model.pkl`
6. Save evaluation results to `outputs/results.json`
7. Print the metrics to standard output

If `data/winequality-red.csv` is missing, the script downloads it automatically from UCI.

## Before You Push

Open `train.py` and update:

- `STUDENT_NAME`
- `ROLL_NO`

Also edit the `EXPERIMENT_CONFIG` block for each experiment.

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python train.py
```

## GitHub Actions Workflow

The workflow runs on:

- Push to `main`
- Pull request targeting `main`

It will:

1. Set up Python
2. Install dependencies
3. Run `train.py`
4. Add MSE and R2 Score to the GitHub Actions Job Summary
5. Upload the trained model and results JSON as artifacts

## Suggested Experiment Commit Messages

- `Model-LinearRegression, testsplit-0.2, preprocessing-none`
- `Model-Ridge, alpha-1.0, testsplit-0.2, preprocessing-standard`
- `Model-Lasso, alpha-0.1, testsplit-0.2, preprocessing-standard, feature-kbest`

