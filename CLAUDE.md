# BrainLes package template

This repository is the template for new BrainLesion Python packages (Poetry). `PACKAGE_NAME` and `package_name` in `README.md`, `pyproject.toml`, `docs/` and `package_name/` are placeholders that a new package replaces. This file and the Claude workflow are copied into every package created from the template, so adapt this `CLAUDE.md` to the new package (what it is, commands, what a review has to check) after creating it.

## Layout
- `package_name/`: package, `tests/`: pytest suite, `docs/`: Sphinx documentation, `CONTRIBUTING.md`, `.github/workflows/`: autoformat (black, comment `/format` on a pull request), lint, tests and release.

## Commands
```bash
poetry install --with dev
poetry run pytest
```
Versions come from git tags (poetry-dynamic-versioning).

## Review points for changes to the template
- A change must work for a package that has replaced the placeholders. Check that no real package name, path or URL is hard-coded.
- Keep the workflows in line with the shared ones in BrainLesion/BrainLes.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude only reviews and answers in this repository, it does not push to branches.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: it is done automatically by black (a maintainer comments `/format` on the pull request).
- Check that a change keeps the public API and the documented behavior (README, `docs/`) consistent, and that new behavior has a test.
