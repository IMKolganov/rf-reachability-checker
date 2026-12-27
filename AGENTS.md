# Rules for AI agents

RF Reachability Checker: DNS, TCP and HTTP checks run from a server in Russia. Python, Flask, plus a standalone CGI bundle for FTP-only shared hosting. See [README.md](README.md).

## Git workflow

- Never push to `main` or `develop` directly, never force-push them. Only through pull requests.
- Every branch, whatever its name or size (features, fixes, docs, dependency bumps), goes by PR into `develop`. `main` receives changes only by PR from `develop`: no other branch may target `main`.
- `develop` is the GitHub default branch; still set the PR base explicitly (`gh pr create --base develop`).
- Cut new branches from an up-to-date `develop` (`git fetch` first).
- Never merge PRs without an explicit request from the user.
- Before finishing, leave no uncommitted edits or temporary worktrees behind; if something must stay uncommitted, say so.

## Versioning

- Any change that will reach `main` bumps the version, fixes and dependency bumps included.
- Semver: new feature -> minor, fix or small change -> patch, breaking change -> major.
- The version is the `project-version` label. Change all four together: `templates/index.html`, `templates/docs.html`, `http-cgi/index.html`, `http-cgi/docs.html`.

## Two deployment copies

The CGI bundle in `http-cgi/` does not import from the Flask app. Apply every change to both sides:

| Flask/WSGI | CGI |
| --- | --- |
| `app/checker.py` | `http-cgi/lib/checker.py` |
| `static/app.js`, `static/style.css` | `http-cgi/static/app.js`, `http-cgi/static/style.css` |
| `templates/*.html` | `http-cgi/*.html` |
| `static/openapi.json` | `http-cgi/openapi.json` (differs on purpose: CGI paths) |
| `app/main.py` | `http-cgi/check.cgi` |

After changing CGI CSS or JS, set the `?v=` values in `http-cgi/index.html` and `http-cgi/docs.html` to the first 12 characters of the file's SHA-256.

## Checks

Run `pytest -q` (from `.venv`) before every commit that touches Python.

## Security

- This repository is public. Never commit credentials, real hostnames or IP addresses of the hosting.
- Secrets live only in `deploy/credentials.local.env` (gitignored). Do not print its contents.
- Do not run `deploy/upload.py` (it changes the live hosting) unless the user asks.
