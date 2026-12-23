# BrainLes package template

This repository is the template for new BrainLesion Python packages (Poetry). `PACKAGE_NAME` and `package_name` in `README.md`, `pyproject.toml`, `docs/` and `package_name/` are placeholders that a new package replaces. This file and the Claude workflow are copied into every package created from the template, so adapt this `CLAUDE.md` to the new package (what it is, commands, what a review has to check) after creating it.

## Layout
- `package_name/`: package, `tests/`: pytest suite (only `test_dummy.py`), `docs/`: Sphinx documentation, `CONTRIBUTING.md`, `.github/workflows/`: autoformat (black, triggered by a comment on a pull request), lint, tests and release.

## Commands
```bash
poetry install
poetry run pytest
```
Versions come from git tags (poetry-dynamic-versioning).

## Review points for changes to the template
- A change must work for a package that has replaced the placeholders. Check that no real package name, path or URL is hard-coded.
- Keep the workflows in line with the shared ones in BrainLesion/BrainLes.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to the default branch and never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: the lint workflow checks it with black, and a separate autoformat workflow fixes it. Never write a slash command (a word that starts with `/`) in a comment, because comments can trigger that workflow.
- Check that a change keeps the documented behavior (README, `CONTRIBUTING.md`, `docs/source`) consistent.
