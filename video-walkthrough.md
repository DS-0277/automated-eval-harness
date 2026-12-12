# Video Walkthrough Command Guide

This guide contains the commands used in the 5–7 minute assignment demo.
Run them from the repository root:

```bash
cd /Users/sendara/Documents/Codex/automated-eval-harness
```

## Six-step presentation script

### Step 1 — Environment setup

State: “I created the Python project, repository layout, configuration, and 50-case benchmark.”

```bash
uv sync
find src tests data .github -maxdepth 3 -type f | sort
```

### Step 2 — AI-generated draft

State: “I used an AI coding assistant to draft the schemas, judge, harness, and CI workflow.”

```bash
sed -n '1,120p' ai_prompt_log.md
```

### Step 3 — Audit and verification

State: “I audited leakage, thresholds, determinism, secrets, JSON output, and concurrency, then fixed the identified issues.”

```bash
sed -n '120,260p' ai_prompt_log.md
```

### Step 4 — Interactive dashboard

State: “This Streamlit dashboard provides a visual view of the saved evaluation results.”

Run Streamlit from the project root. Streamlit will use its normal local port
and open the browser automatically:

```bash
uv run streamlit run src/app.py
```

The terminal will display the local URL, usually `http://localhost:8501`.

Show only the web interface:

- Approval or blocked status.
- Summary metric cards.
- Failed-case table.
- Context and answer comparison.
- Threshold simulator.

### Step 5 — QA test suite

State: “The six tests verify grounded answers, hallucinations, safety refusals, and threshold exits.”

```bash
uv run pytest -p no:rerunfailures -v
```

Expected result: six tests pass.
These tests use mocked judge responses and do not make API calls.

### Step 6 — GitHub Actions demonstration

State: “The baseline passes, the feature branch introduces speculation, and GitHub Actions blocks the pull request when the gate fails.”

```bash
git switch main
uv run python -m src.harness --mode openai \
  --report-file artifacts/main_openai_report.md \
  --result-file artifacts/main_openai_run.json
git switch feature/prompt-update
uv run python -m src.harness --mode openai \
  --report-file artifacts/feature_openai_report.md \
  --result-file artifacts/feature_openai_run.json
```

Show the Actions failure and Markdown pull-request comment. Never display `.env` or an API key.

## Environment and baseline

```bash
uv sync
cp .env.example .env
uv run python -m src.harness --mode openai
cat artifacts/evaluation_report.md
```

The live presentation uses the OpenAI judge. For deterministic local checks
without API calls, use:

```bash
uv run python -m src.harness --mode mock
```

## Streamlit dashboard

```bash
uv run streamlit run src/app.py
```

The dashboard reads the saved files in `artifacts/*.json`. Open the local URL
shown by Streamlit, then demonstrate the overview cards, failed-case filter,
case diff viewer, and threshold simulator.

## Deliberate regression demonstration

This command adds unsupported speculative text to factual answers. The gate
should return exit code 1 and write a blocked report:

```bash
uv run python -m src.harness \
  --mode openai \
  --creative \
  --report-file artifacts/regression_report.md \
  --result-file artifacts/regression_run.json
echo "exit code: $?"
cat artifacts/regression_report.md
```

## QA tests

```bash
uv run pytest -v
```

If the optional `pytest-rerunfailures` plugin cannot bind its local status
socket in a restricted environment, use the equivalent assignment suite with
that unrelated plugin disabled:

```bash
uv run pytest -p no:rerunfailures -v
```

## Useful inspection commands

```bash
find src tests data .github -maxdepth 3 -type f | sort
sed -n '1,240p' ai_prompt_log.md
sed -n '1,220p' .github/workflows/eval_gate.yml
```

## GitHub demonstration commands

```bash
git checkout main
git checkout -b feature/prompt-update
git status
git add .
git commit -m "Add evaluation harness and regression gate"
git push -u origin feature/prompt-update
```

After opening the pull request, show the Actions run, the red failed check,
and the Markdown evaluation comment. Do not print or commit `.env` or any API
key.
