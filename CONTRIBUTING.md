# Contributing to this Template

This document is for EdgeRed engineers who want to **improve the template itself** — fixing bugs, adding new tooling defaults, or updating documentation.

For help using the template in your own project, see the [README](README.md).

---

## Who Can Contribute

Any EdgeRed engineer. Changes to this template affect every new project created from it, so all PRs require review from the platform team before merging.

---

## What Belongs in This Template

Good candidates for template changes:

- Tooling upgrades (new ruff version, new pre-commit hook, updated CI action)
- New company-wide standards (e.g. adding a required linting rule)
- Bug fixes in documentation or scripts
- New AI development defaults (env vars, CodeRabbit rules, CLAUDE.md sections)

Not suitable for this template:

- Project-specific business logic
- Dependencies only one project needs
- Workarounds for a single team's setup

---

## How to Propose a Change

1. **Open an issue first** for anything beyond a trivial fix — describe the problem and proposed solution before writing code. This avoids wasted effort if the change isn't aligned with the company standard.

2. **Create a branch** off `master`:

   ```bash
   git checkout -b fix/short-description
   # or
   git checkout -b feat/short-description
   ```

3. **Make your changes.** Run checks locally before pushing:

   ```bash
   make all-checks
   ```

4. **Open a pull request** against `master`. The PR template will appear automatically — fill it in. Tag the platform team for review.

5. **After merging**, announce in the engineering Slack channel (`#engineering-standards`) so teams know to pull the update into their projects if applicable.

---

## Versioning and Sync

This template is not versioned — it is a living standard. When you update tooling versions (ruff, mypy, pre-commit-hooks), follow the sync rules in [README Section 13](README.md#13-regular-maintenance-plan) to keep the three copies of each version in sync.

---

## Questions

Post in `#engineering-standards` on Slack or open a GitHub issue.
