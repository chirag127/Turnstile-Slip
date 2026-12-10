# Turnstile-Slip (fork)

Fork of `Iruko233/Turnstile-Slip`. It is a small Node.js HTTP service. It opens
a target URL in a CloakBrowser (Puppeteer) window, clicks the Cloudflare
Turnstile widget when one appears, and returns the page title, user agent and
cookies (including `cf_clearance`) as JSON.

Remotes: `origin` is `chirag127/Turnstile-Slip`, `upstream` is
`Iruko233/Turnstile-Slip`. Default branch on both: `main`.

## Files

- `captchaSolver.js`: the whole service (Express on port 3000, route `/api`).
- `test.py`: manual check script. It needs the service running on
  `127.0.0.1:3000` and the Python `requests` package.
- `README.md`: upstream usage docs in Chinese and English.
- `assets/`: demo screenshots used by the README.

## Commands

There is no build step, no automated test suite, no linter and no CI.

| Job | Command |
| --- | --- |
| Install | `npm i` |
| Start (Chinese logs) | `npm start` or `node captchaSolver.js` |
| Start (English logs) | `node captchaSolver.js --lang=en` |
| Syntax check | `node --check captchaSolver.js` |
| Manual end-to-end check | `python test.py` (service must be running) |

Healthy output:

- `node --check captchaSolver.js` prints nothing and exits 0.
- Start with `--lang=en` logs a line like
  `[2026-12-10 12:00:00] info: Server is running at http://localhost:3000`.
- `GET /api?target=<url>&fast=true` returns JSON with `title`, `userAgent`
  and `cookie`. A missing `target` returns `400 Bad Request`.

## Constraints

- This is a fork. Commit only on the fork's `main`. Upstream PRs use a
  short-lived branch cut from `upstream/main`; delete it after the PR closes.
- Keep diffs small; do not reformat upstream code.
- The service launches a real, non-headless browser. Do not start it in
  automated agent runs unless the task asks for it, and stop it afterwards.
- Never commit real cookies, proxy credentials or user paths.
- The repo is public. Run a secret scan before every push.

## Knowledge

Durable notes live in `okf/index.md` (OKF v0.3).
