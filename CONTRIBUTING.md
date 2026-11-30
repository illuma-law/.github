# Contributing to Illuma public repositories

Thank you for your interest in contributing.

## Finding the right repository and checks

Each repository under `illuma-law` maintains its own build, test, and lint commands in its local `README.md`. Follow the instructions in the repository you are changing:

- Do not assume monorepo tooling applies to standalone repositories.
- Run the repository's documented local checks before opening a pull request (for example, `./tests/run.sh`, `shellcheck`, and `podman build` in `lerd-actions-runner`, or YAML/Markdown validation in `.github`).
- Repositories with local templates or `CONTRIBUTING.md` files override these organization defaults.

## Confidentiality and synthetic examples

Never commit or paste confidential client evidence, case files, production data, runner registration tokens, API keys, or credentials into issues, pull requests, logs, or test fixtures. Always use minimal synthetic examples.

## Pull requests

- Keep changes focused and describe motivation, compatibility impact, and the local checks you ran.
- Do not open pull requests to report security vulnerabilities; see [SECURITY.md](SECURITY.md).
