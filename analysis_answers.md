# Analysis Answers

## 1. How did GitHub Actions improve experiment reproducibility?

GitHub Actions improved reproducibility by running the same workflow steps automatically
for every push or pull request. This ensured that dependency installation, model training,
metric computation, and artifact generation followed a consistent process for each
experiment.

## 2. How easy was it to compare results across runs?

It became easier to compare results because each workflow run produced a Job Summary with
the same metrics and also stored a `results.json` artifact. This created a uniform record
for each experiment, making it simple to compare performance across commits.

## 3. What role does Git commit history play in experiment tracking?

Git commit history acts as an experiment log. Each commit captures the exact code changes
made for a model configuration, preprocessing choice, or hyperparameter update. Meaningful
commit messages help identify what changed between experiments.

## 4. What were the benefits of this approach compared to Lab 1?

Compared to Lab 1, this approach adds automation, consistency, and traceability. Training
and evaluation no longer depend on manually running commands each time, and each run keeps
artifacts and summaries linked to a specific commit in GitHub.

## 5. What limitations does this approach have?

This approach still requires manual editing of the training script for every experiment,
so it does not scale as well as parameterized pipelines. It also depends on GitHub Actions
runtime availability and may be slower than running quick local experiments during
development.
