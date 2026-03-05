## Cursor Cloud specific instructions

This repository is a **non-code workflow template** — it contains only a `README.md` and a GitHub Issue template (`.github/ISSUE_TEMPLATE/daily_update.yml`) for intern daily standup tracking.

- **No dependencies, build system, linting, tests, or runnable application exist.**
- The only artifact to validate is the YAML issue template. Use `python3 -c "import yaml; yaml.safe_load(open('.github/ISSUE_TEMPLATE/daily_update.yml'))"` to check syntax.
- All "product" functionality lives in GitHub Issues (the template auto-populates when users create a new issue via the GitHub UI).
- Changes to this repo are limited to editing Markdown or the YAML issue template.
