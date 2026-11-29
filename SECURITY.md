# Security

## How to report

Use GitHub's private vulnerability report on this repo: the **Security** tab, then **Report a vulnerability**. Please don't open a public issue for a security problem.

## What there is to protect

Heavy Light is static HTML: no server, no sign-in, no stored data, and the pages make no network calls. What needs protecting is the build and its checks. A change there could ship broken or unsafe pages without anyone seeing it.

- **Risky paths**: `.github/`, `tests/`, `tools/`, the two Playwright configs and `README-brief-repo-rules.md`. The owner reviews and merges every PR that touches one of them. The list is in `.github/CODEOWNERS`, and the reasons are in `README-brief-repo-rules.md`.
- **`main` is protected**: three required checks, squash merges only, no force push, no branch delete, and a branch must be up to date before it merges.

## The checks

| Check | What it stops | Its test |
|---|---|---|
| `rebuild` | A committed page that no longer matches what its source builds | `tools/check_build.py` |
| `pages` | Script errors, sideways scroll, overlapping blocks and accessibility failures, at 375 and 1280 px, light and dark | `tests/pages.spec.mjs` (Playwright and axe) |
| `screens` | A look change that merges unseen: the PR's pages are compared pixel for pixel with `main`'s, and any difference needs the owner's `looks-ok` label | `tests/screens.spec.mjs` |
