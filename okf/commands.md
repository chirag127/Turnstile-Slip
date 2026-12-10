---
type: Reference
description: Install, start, syntax-check and manual test commands for Turnstile-Slip.
tags: [commands, setup]
generated: { by: claude-code, at: 2026-12-10 }
sources:
  - id: readme
    resource: README.md
    title: README.md in this repo
  - id: pkg
    resource: package.json
    title: package.json in this repo
  - id: test
    resource: test.py
    title: test.py in this repo
---

# Commands

The repo has no build, no automated tests, no linter and no CI workflow.

| Job | Command | Healthy result |
| --- | --- | --- |
| Install | `npm i`[^readme] | Packages install with exit 0 |
| Start | `npm start`[^pkg] or `node captchaSolver.js` | Logs `Server is running at http://localhost:3000` (English) |
| English logs | `node captchaSolver.js --lang=en`[^readme] | Same, with English log text |
| Syntax check | `node --check captchaSolver.js` | No output, exit 0 |
| Manual test | `python test.py`[^test] | Prints the target status without bypass, the API JSON, then the target status with the returned cookie |

## Notes

- `test.py` calls `http://127.0.0.1:3000/api` with
  `target=https://nopecha.com/demo/cloudflare&fast=true`. Start the service
  first. It needs the Python `requests` package.
- The service opens a visible browser window, so it needs a desktop session.

[^readme]: `README.md`, Getting Started section, read 2026-12-10.
[^pkg]: `package.json` `scripts.start`, read 2026-12-10.
[^test]: `test.py`, read 2026-12-10.
