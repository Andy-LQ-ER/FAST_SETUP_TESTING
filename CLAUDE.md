# CLAUDE.md

This file provides project context for Claude Code. Update each section when you initialise a new project from this template.

---

## Project Overview

**Name:** your-project-name
**Description:** What this project does and why it exists.
**Primary language:** Python 3.12
**Main use case:** <!-- e.g. "LLM-powered document classifier", "RAG pipeline for internal knowledge base" -->

---

## Architecture

<!-- Describe the high-level structure. Example:
- `src/<package>/` — core business logic
- `src/<package>/llm/` — all LLM client code (prompts, API calls, response parsing)
- `src/<package>/api/` — FastAPI routes
- `tests/` — pytest test suite
-->

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Dependency management | uv |
| LLM SDK | <!-- e.g. anthropic, openai, langchain --> |
| Testing | pytest |
| Linting / formatting | Ruff |
| Type checking | mypy (strict) |
| CI | GitHub Actions + Super-Linter |

---

## Development Commands

```bash
make install-dev    # install deps + pre-commit hooks
make all-checks     # lint + format-check + type-check + tests
make test           # run tests only
make lint-fix       # auto-fix lint issues
```

---

## Code Conventions

- All functions and public APIs must have type annotations (mypy strict mode is enforced)
- Use `pathlib.Path` for all file system operations, never `os.path`
- Use `logging` for output, never `print` in production code
- Docstrings follow Google style (enforced by Ruff `D` rules)
- Environment variables are loaded via `os.environ` or a settings class — never hardcoded

---

## AI / LLM Conventions

- **Never hardcode model names** — always read from `AI_MODEL` env var
- **Always set `max_tokens`** — never call the API without an explicit cap
- **Never log full prompt or response payloads** in production (PII / confidentiality risk)
- **Validate LLM responses** before using them — do not assume structure or content
- **Wrap all API calls** in try/except and handle `RateLimitError`, `APIStatusError` explicitly
- **Prompt templates** live in dedicated files (e.g. `src/<package>/prompts/`), not inline strings
- **Never pass raw user input directly to an LLM** without sanitisation (prompt injection risk)

---

## Things Claude Should Never Do

- Never use `os.system()` or `subprocess` unless explicitly asked
- Never remove type annotations to make mypy pass — fix the types instead
- Never commit secrets, API keys, or credentials — use `.env` and `os.environ`
- Never use `except Exception: pass` — always handle or re-raise with context
- Never bypass pre-commit hooks with `--no-verify`
- Never generate or modify `uv.lock` or `terraform/.terraform.lock.hcl` manually

---

## Testing Expectations

- New features require unit tests in `tests/`
- Tests must cover error paths, not just the happy path
- Mock all external API calls (LLM, databases, HTTP) — tests must run offline
- Aim for >80% coverage; check with `make test-cov`

---

## References

- [README.md](README.md) — full setup and workflow guide
- [pyproject.toml](pyproject.toml) — dependencies, linting rules, mypy config
- [.coderabbit.yaml](.coderabbit.yaml) — AI code review configuration
- [.github/workflows/ci.yml](.github/workflows/ci.yml) — CI pipeline
