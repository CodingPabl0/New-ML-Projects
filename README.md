# New-ML-Projects

A collection of machine learning projects and experiments.

## Project Structure

```
New-ML-Projects/
├── data/                  # Datasets (raw & processed — gitignored by default)
│   ├── raw/
│   └── processed/
├── notebooks/             # Jupyter notebooks for exploration & analysis
├── src/                   # Source code (reusable modules)
│   ├── __init__.py
│   ├── data/              # Data loading & preprocessing
│   ├── models/            # Model definitions
│   └── utils/             # Shared utilities
├── models/                # Saved model artifacts (gitignored by default)
├── outputs/               # Results, plots, reports (gitignored by default)
├── tests/                 # Unit tests
├── .gitignore
├── requirements.txt       # Python dependencies
├── CLAUDE.md              # Claude Code project context
└── README.md
```

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/CodingPabl0/New-ML-Projects.git
cd New-ML-Projects
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Working Across Multiple Machines

Always sync before starting work:

```bash
git pull origin main
```

Always commit and push when done:

```bash
git add .
git commit -m "describe what you changed"
git push origin main
```

## Branching Workflow

```bash
# Create a branch for a new experiment or feature
git checkout -b experiment/my-new-model

# Push the branch to GitHub
git push -u origin experiment/my-new-model

# Merge back to main when ready
git checkout main
git merge experiment/my-new-model
git push origin main
```

## Versioning Conventions

| Branch prefix       | Purpose                        |
|---------------------|--------------------------------|
| `main`              | Stable, working code           |
| `experiment/`       | ML experiments & prototypes    |
| `feature/`          | New features or scripts        |
| `fix/`              | Bug fixes                      |

Commit message format:
```
feat: add CNN model for image classification
data: add preprocessing pipeline for tabular data
fix: correct label encoding in dataset loader
experiment: test learning rate schedules on ResNet
```

## Notes on Large Files

- **Do not commit** large datasets or model weights to git.
- Store them in `data/raw/` or `models/` (both gitignored).
- Consider [Git LFS](https://git-lfs.com/) or cloud storage (S3, GDrive) for large files.