---
type: Architecture
description: How captchaSolver.js handles one /api request, from browser launch to the JSON reply.
tags: [architecture, express, cloakbrowser]
generated: { by: claude-code, at: 2026-12-10 }
sources:
  - id: solver
    resource: captchaSolver.js
    title: captchaSolver.js in this repo
  - id: pkg
    resource: package.json
    title: package.json in this repo
---

# Architecture

One file, `captchaSolver.js`, holds the whole service[^solver].

## Request flow

1. Express listens on port 3000 (hard-coded) and serves `GET /api`.
2. Query parameters: `target` (required), `fast=true`, `proxy`, `ua`.
   Without `target` the route returns `400 Bad Request`.
3. `openBrowser` imports `launch` from `cloakbrowser/puppeteer` and starts a
   non-headless browser with `humanize: true`.
   - `ua` sets `--user-agent` and derives `--fingerprint-platform` and
     `--fingerprint-brand-version` from the UA string.
   - `proxy` sets the launch proxy and `geoip: true`.
4. The page loads with `waitUntil: "domcontentloaded"` and a 60 s
   navigation timeout.
5. If the HTML contains `challenge-platform`, a 1 s interval runs
   `checkTurnstile`. It finds the wrapper of
   `input[name="cf-turnstile-response"]`, checks its size, waits 1.5 to 2.5 s
   and clicks near the box's top-left corner with a small random offset.
6. Fast mode polls cookies once a second for up to 20 s and stops when
   `cf_clearance` appears. Normal mode waits fixed 10 s periods.
7. The reply is `{ title, userAgent, cookie }`. The browser always closes in
   a `finally` block. Errors return `500 Internal Server Error`.

## Other details

- Logs use winston at `debug` level. Messages are Chinese by default and
  English with `--lang=en`.
- `package.json` also lists `puppeteer-real-browser`, `playwright-core`,
  `puppeteer-core`, `chalk` and `mmdb-lib`; the current source imports only
  `express`, `winston` and `cloakbrowser`[^pkg].

[^solver]: `captchaSolver.js`, read 2026-12-10.
[^pkg]: `package.json`, read 2026-12-10.
