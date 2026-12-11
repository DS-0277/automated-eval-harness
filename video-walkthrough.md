# Video Walkthrough Command Guide

This guide contains the commands used in the 5–7 minute assignment demo.
Run them from the repository root:

```bash
cd /Users/sendara/Documents/Codex/automated-eval-harness
```

## Environment and baseline

```bash
uv sync
cp .env.example .env
uv run python -m src.harness --mode mock
cat artifacts/evaluation_report.md
```

The mock mode is deterministic and does not require an API key. For an actual
OpenAI judge run, set `OPENAI_API_KEY` in `.env` and use:

```bash
uv run python -m src.harness --mode openai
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
  --mode mock \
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
