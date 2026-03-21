# CLAUDE.md — Project Context for Claude Code

## Project
New-ML-Projects: a collection of ML experiments and scripts.

## Language & Stack
- Python 3.10+
- scikit-learn, pandas, numpy, matplotlib
- Jupyter notebooks for exploration
- pytest for testing

## Directory Layout
- `src/` — importable Python modules
- `notebooks/` — exploratory Jupyter notebooks
- `data/` — datasets (not committed to git)
- `models/` — saved model artifacts (not committed to git)
- `outputs/` — plots, reports, results (not committed to git)
- `tests/` — unit tests

## Conventions
- Virtual env: `.venv/` (never commit)
- Secrets in `.env` (never commit)
- Branch naming: `experiment/`, `feature/`, `fix/`
- Run tests with: `pytest tests/`
- Lint with: `ruff check src/`

## Multi-machine Workflow
This repo is used on multiple macOS machines. Always pull before starting and push when done.
