# Multimoco Web frontend

## Deployment (CI/CD)

Pushing to `main` builds and deploys the app through GitHub Actions on the
self-hosted runner on Red Hen. The workflow:

1. checks out the code;
2. installs dependencies with pnpm and runs the tests;
3. builds the app;
4. runs `/usr/local/sbin/lope-multimoco-web-deploy`, which copies the build to
   a new release in `/opt/lope/services/multimoco-web/releases/`, restarts the
   `multimoco-web` service and checks `/api/health`. If the check fails, it
   switches back to the previous release and the job fails.

Monitor deployments in the **Actions** tab on GitHub, or with `gh run watch`.

## Running service

The app runs as the `multimoco-web` systemd service on Red Hen, as the
`lope-multimoco-web` account, on port 4000 behind Red Hen's nginx. It is
the lab service `service.multimoco-web`; its runbook is in
`lopentu/server-utils` under `services/multimoco-web/`.

```bash
systemctl status multimoco-web
journalctl -u multimoco-web -f
sudo systemctl restart multimoco-web
curl -fsS http://127.0.0.1:4000/api/health
```

| Piece | Location |
| --- | --- |
| Releases | `/opt/lope/services/multimoco-web/releases/`, `current` points to the live one |
| Node.js | `/opt/lope/services/multimoco-web/node` (18.20.4) |
| Runtime settings | `/etc/lope/secrets/multimoco-web/env` (root only) |
| Runtime cache | `/srv/lope/services/multimoco-web/next-cache` |

The running app reads `MONGODB_URI`, `MONGO_DB` and `GC_API_KEY` from
`/etc/lope/secrets/multimoco-web/env`. The repository secrets in GitHub
(**Settings → Secrets and variables → Actions**) are used only for the tests
and the build. When a value changes, update both.

## Prerequisites

- Node.js 18.20.4 (see `.nvmrc`)
- pnpm
- MongoDB server — connection set via `MONGODB_URI` environment variable

Copy `.env.local.example` to `.env.local` and fill in values for local development:
```
MONGODB_URI=...
MONGO_DB=...
GC_API_KEY=...
```

The codebase is bootstrapped with `create-next-app`.

## Local Development

```bash
pnpm install
pnpm run dev
```

## Health Check

`GET /api/health` performs a lightweight MongoDB `ping` and returns:

- HTTP 200 with `{"status":"healthy","database":"connected"}` when the database is reachable.
- HTTP 503 with `{"status":"unhealthy","database":"disconnected"}` otherwise.

The response is not cached and does not expose connection details. Run the focused
tests with `pnpm test`. Production deployment runs them before building or
restarting the service.

## Build & Export (Static)

For the GitHub Pages static export:

* Checkout static-render branch, merge other branches if necessary
```bash
git checkout static-render
```

* Set environment variable
```bash
export MULTIMOCO_STATIC_BUILD=1
```

* Build
```bash
pnpm next build && pnpm next export -o docs
```

* Make sure `.nojekyll` is present in `docs/` (GitHub Pages needs it to disable Jekyll)

* Push to GitHub
```bash
git push
```
