# Contributing to NovaCRM

First off — thank you for taking the time to contribute! 🎉  
This guide will get you from zero to a merged pull request as efficiently as possible.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Report a Bug](#how-to-report-a-bug)
- [How to Request a Feature](#how-to-request-a-feature)
- [Development Setup](#development-setup)
- [Branch & Commit Conventions](#branch--commit-conventions)
- [Pull Request Process](#pull-request-process)
- [Code Style](#code-style)

---

## Code of Conduct

This project follows a standard open-source Code of Conduct. Be respectful, constructive, and professional in all interactions.

---

## How to Report a Bug

1. Search [existing issues](../../issues) first to avoid duplicates.
2. Open a new issue using the **Bug Report** template.
3. Include: Python version, OS, full stack trace, and steps to reproduce.

---

## How to Request a Feature

1. Open an issue using the **Feature Request** template.
2. Describe the problem you're solving, not just the solution.
3. If the feature is substantial, wait for maintainer approval before building it.

---

## Development Setup

```bash
# 1. Fork and clone
git clone https://github.com/nadir-sheikh09/NovaCRM.git
cd NovaCRM

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows

# 3. Install all dependencies (including dev tools)
pip install -r requirements.txt

# 4. Set up your environment
cp .env.example .env
# Set USE_MOCK_INTEGRATIONS=true — no real API keys needed for development

# 5. Run the test suite
pytest tests/ -v

# 6. Start the dev server
uvicorn api.main:app --reload --port 8000
```

---

## Branch & Commit Conventions

### Branches

| Prefix | Use For |
| :--- | :--- |
| `feat/` | New features |
| `fix/` | Bug fixes |
| `docs/` | Documentation improvements |
| `refactor/` | Code restructuring (no behaviour change) |
| `test/` | Adding or fixing tests |
| `chore/` | Build, CI, dep updates |

**Example:** `feat/streaming-sse-responses`

### Commits

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add streaming SSE endpoint for real-time agent progress
fix: resolve hardcoded path in settings.py database_url default
docs: update API reference with deal analysis examples
refactor: extract PII masking into a dedicated utility module
test: add integration tests for lead enricher node
```

---

## Pull Request Process

1. Ensure all existing tests pass: `pytest tests/ -v`
2. Add tests for any new functionality.
3. Update relevant documentation and the `README.md` if behaviour changes.
4. Fill out the PR template completely.
5. Request a review — PRs require at least **1 approving review** before merge.
6. Squash commits before merging into `main`.

---

## Code Style

- **Formatter**: [`black`](https://github.com/psf/black) — `black .`
- **Linter**: [`ruff`](https://github.com/astral-sh/ruff) — `ruff check .`
- **Type Checking**: [`mypy`](https://mypy-lang.org/) — `mypy .`
- **Docstrings**: Google style for all public functions and classes.
- **No bare `except:`** — always catch specific exceptions.
- **No secrets in code** — use environment variables via `config/settings.py`.

---

Thank you for making NovaCRM better! 🚀
