# illuma-law/.github

Organization profile and default community health repository for [illuma.law](https://www.illuma.law/).

## Contents

- `profile/README.md` — Public GitHub organization overview rendered at [github.com/illuma-law](https://github.com/illuma-law).
- `profile/banner.png` and `profile/assets/` — Canonical brand banner, avatar reference, and repository social preview assets (see [`profile/assets/PROVENANCE.md`](profile/assets/PROVENANCE.md)).
- `CONTRIBUTING.md`, `SUPPORT.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` — Organization-wide default community health files inherited by repositories without local equivalents.
- `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md` — Default issue forms and pull request template inherited where repositories do not define local templates.

## Inheritance and local overrides

GitHub inherits default community files and templates into repositories that lack local equivalents (including private repositories such as `illuma-law/illuma` and `illuma-law/lerd-actions-runner-validation`). Repositories that define local files (for example, `illuma/.github/PULL_REQUEST_TEMPLATE.md`) retain precedence over organization defaults.

## Local validation

Validate YAML issue forms, Markdown internal links, and profile content checks before opening a pull request:

```sh
python3 - <<'PY'
import glob, pathlib, re, yaml

for path in glob.glob(".github/ISSUE_TEMPLATE/*.yml"):
    with open(path, encoding="utf-8") as f:
        yaml.safe_load(f)

for md in glob.glob("**/*.md", recursive=True):
    text = pathlib.Path(md).read_text(encoding="utf-8")
    for target in re.findall(r"\[[^\]]+\]\(([^)#]+)\)", text):
        if "://" in target or target.startswith("mailto:"):
            continue
        resolved = (pathlib.Path(md).parent / target).resolve()
        assert resolved.exists(), f"{md}: broken link target {target}"
print("checks passed")
PY
```
