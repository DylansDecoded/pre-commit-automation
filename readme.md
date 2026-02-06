# Pre-Commit Automation (Shared Config)

Centralized pre-commit configuration for Python, SQL, and YAML linting. Drop a single `mise.toml` into any repo and everything bootstraps automatically — no `pipenv install ruff sqlfluff pre-commit`, no scripts to `chmod +x`.

## How It Works

```
Your Repo                          This Repo (shared config)
┌──────────────────────┐           ┌──────────────────────────┐
│ mise.toml            │──pulls──▶ │ .pre-commit-config.yaml  │
│ Pipfile / uv.lock    │  configs  │ ruff.toml                │
│ (your code)          │           │ .sqlfluff                │
└──────────────────────┘           └──────────────────────────┘
        │
        ▼
  developer runs `cd repo/`
        │
        ▼
  mise auto-detects:
    • Python version (from Pipfile OR uv.lock OR pyproject.toml)
    • Package manager (uv vs pipenv)
        │
        ▼
  installs python, syncs configs, wires git hooks
```

## Developer Setup (One-Time)

```bash
# 1. Install mise
brew install mise

# 2. Activate in your shell
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc   # or ~/.bashrc
source ~/.zshrc

# 3. Trust your project directories (optional, prevents prompts)
mise settings set trusted_config_paths '["~/repos", "~/work"]'
```

## Adding to a New Repository

1. Copy `mise.consumer.toml` from this repo into your project root as `mise.toml`:

```bash
curl -o mise.toml https://raw.githubusercontent.com/DylansDecoded/pre-commit-automation/main/mise.consumer.toml
```

2. That's it. Next time you (or anyone) `cd`s into the repo with mise activated, everything bootstraps automatically.

## What Gets Detected

The `mise.toml` inspects your project files in priority order to determine **Python version** and **package manager**:

| Priority | File               | Key / Field                      | Example              | Package Manager |
|----------|--------------------|----------------------------------|----------------------|-----------------|
| 1        | `.python-version`  | entire file contents             | `3.12`               | uv              |
| 2        | `pyproject.toml`   | `requires-python` in `[project]` | `requires-python = ">=3.12"` | uv     |
| 3        | `uv.lock`          | `requires-python` (top-level)    | `requires-python = ">=3.12"` | uv     |
| 4        | `Pipfile`          | `python_version` in `[requires]` | `python_version = "3.10"`    | pipenv |
| 4        | `Pipfile`          | `python_full_version`            | `python_full_version = "3.10.12"` | pipenv |
| 5        | *(none found)*     | fallback                         | `3.10`               | pip venv        |

### uv-managed repo example

```
myproject/
├── mise.toml                ← copied from this repo
├── pyproject.toml           ← requires-python = ">=3.12"
├── uv.lock                  ← requires-python = ">=3.12"
├── .python-version          ← 3.12 (created by `uv python pin`)
└── src/
```

### pipenv-managed repo example

```
myproject/
├── mise.toml                ← copied from this repo
├── Pipfile                  ← [requires] python_version = "3.10"
├── Pipfile.lock
└── src/
```

## Available Tasks

All tasks run via `mise run <task>` — no scripts, no chmod, no virtualenv activation needed:

| Command                   | What It Does                                                  |
|---------------------------|---------------------------------------------------------------|
| `mise run setup`          | Full bootstrap: detect python, sync configs, install tools    |
| `mise run detect-python`  | Show detected Python version and package manager              |
| `mise run sync-config`    | Pull latest configs from shared repo                          |
| `mise run install-tools`  | Install pre-commit/ruff/sqlfluff via detected package manager |
| `mise run lint`           | Run all pre-commit hooks on every file                        |
| `mise run update-config`  | Pull latest configs + clean and reinstall hooks               |
| `mise run check-python`   | Show detection results and which project files exist          |

## What Gets Installed

### Git Hooks (via pre-commit)

| Hook                        | Tool      | Version | What It Checks                           |
|-----------------------------|-----------|---------|------------------------------------------|
| `ruff`                      | Ruff      | v0.9.3  | Python lint with auto-fix                |
| `ruff-format`               | Ruff      | v0.9.3  | Python formatting (Black-compatible)     |
| `sqlfluff-fix`              | SQLFluff  | 3.3.0   | SQL formatting for SparkSQL/Databricks   |
| `pretty-format-yaml`        | language-formatters | v2.14.0 | YAML formatting (workflows/, config/) |
| `trailing-whitespace`       | pre-commit-hooks | v5.0.0 | Remove trailing whitespace            |
| `end-of-file-fixer`         | pre-commit-hooks | v5.0.0 | Ensure files end with newline         |
| `check-merge-conflict`      | pre-commit-hooks | v5.0.0 | Detect conflict markers               |
| `check-case-conflict`       | pre-commit-hooks | v5.0.0 | Detect filename case conflicts        |
| `check-yaml`                | pre-commit-hooks | v5.0.0 | Validate YAML syntax                  |
| `check-added-large-files`   | pre-commit-hooks | v5.0.0 | Prevent committing large files        |

### Shared Config Files

| File                      | Purpose                                              |
|---------------------------|------------------------------------------------------|
| `.pre-commit-config.yaml` | Defines which hooks run on commit                    |
| `ruff.toml`               | Python linting rules (lenient: E, W, F, I only)      |
| `.sqlfluff`               | SQL formatting rules (SparkSQL dialect, 2-space indent) |

## Lenient Rules Philosophy

This setup intentionally uses **lenient rules** to focus on major errors only:

### Python (Ruff)
- Catches: Undefined variables, syntax errors, unused imports, import sorting
- Ignores: Line length strictness, naming conventions, docstring requirements

### SQL (SQLFluff)
- Catches: Inconsistent indentation, trailing whitespace, comma placement, aliasing
- Ignores: Keyword/identifier capitalization

### YAML
- Catches: Invalid YAML syntax, inconsistent indentation
- Ignores: Key ordering, quote style preferences

**Future**: Rules can be gradually strengthened as the team adapts.

## Pinning a Config Version

To pin a consumer repo to a specific version of the shared configs, change `shared_ref` in the consumer `mise.toml`:

```toml
[vars]
shared_scripts_repo = "https://github.com/DylansDecoded/pre-commit-automation.git"
shared_ref = "v1.0.0"  # pin to a tag instead of "main"
```

## File Structure

```
pre-commit-automation/          ← this repo
├── mise.toml                   ← mise config for THIS repo
├── mise.consumer.toml          ← the file you copy into consumer repos
├── .pre-commit-config.yaml     ← shared hook config
├── ruff.toml                   ← shared Python lint rules
├── .sqlfluff                   ← shared SQL lint rules
└── readme.md                   ← this file
```
