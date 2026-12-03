# Imagenius — deployment

Target: **https://imagenius.site** on a plain Docker Compose stack on VPS
`77.216.183.80` (Ubuntu 24.04, no control-panel/PaaS layer). Migrated off the
previous ImageAi Max deployment, which ran on Coolify (`coolify.solnix.store`,
VPS `173.212.233.194`, project `xhobjua6tpaabgvebrebhho1`) — that deployment is
being decommissioned once this one is confirmed live.

## Stack layout

Three containers via `docker-compose.yml` in the repo root on the server:

| Service | Image | Notes |
|---|---|---|
| `app` | built from the repo `Dockerfile` | listens on `3000` internally; health check `GET /healthz` |
| `db` | `postgres:16` | fresh volume, **not** a copy of ImageAi Max's data — a rebrand that changes the Shopify `client_id` makes old `Session` rows unusable anyway |
| `caddy` | `caddy:2` | reverse proxy; terminates TLS for `imagenius.site` via automatic Let's Encrypt, forwards to `app:3000` |

No deploy webhook: redeploying means `git pull && docker compose build app && docker compose up -d` on the server.

## How it's wired

- **Source:** `ankur4work/imagenius` on GitHub (renamed from `imageAiMax`),
  branch `main`, built from the Dockerfile on the server itself
  (`docker compose build`).
- **Port:** container `app` listens on `3000`; Caddy is the only service bound
  to `80`/`443` on the host.
- **Migrations:** container start command is `prisma migrate deploy &&
  react-router-serve` (`npm run docker-start`). A healthy container is proof
  the migration applied. Baseline is `0001_init`.
- **Database URL:** `DATABASE_URL` points at the `db` service by its Compose
  service name (`postgresql://...@db:5432/imagenius`) over the Compose
  network — not reachable from outside the host.
- **DNS:** `imagenius.site` must have an A record pointing at `77.216.183.80`
  before Caddy can issue its Let's Encrypt certificate. A missing/stale record
  shows up as a TLS handshake failure, not a 404.

## Secrets (NOT in git)

Set as environment variables for the `app` service — either in a `.env` file
next to `docker-compose.yml` on the server (not committed) or directly in the
compose file's `environment:` block, which is itself gitignored on the server
checkout: `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_APP_URL`, `SCOPES`,
`SHOPIFY_APP_HANDLE`, `DATABASE_URL`, `OPENROUTER_API_KEY`, `SUPPORT_EMAIL`.
All are set and live as of this deployment except `SUPPORT_EMAIL`.

Keep secrets out of the Dockerfile's build stage — `prisma generate` reads only
`schema.prisma` and `react-router build` bundles without executing server
modules, so nothing needs them as build ARGs, and a build ARG persists in
image layer history.

## Shopify app config — pushed

`shopify.app.toml` (redirect URLs, scopes, webhook subscriptions incl. the
mandatory compliance webhook) was pushed via `shopify app deploy --allow-updates`,
released as version **`imagenius-2`**, under org **Pradeep Mahaver**, app
`imagenius` (app id `455377780737`, org id `251871715`).

Authentication for that deploy went through a one-off interactive device-code
login (`shopify app deploy` with no token set — it prints a
`https://accounts.shopify.com/activate-with-code?...` link and polls) because
no app automation token or service account token was available at the time.
For repeatable/non-interactive deploys going forward, create a **service
account token** scoped to this app (Dev Dashboard → Imagenius app → Settings →
"App CLI automation token" → Manage → Add service account → App development
permission) and set it as `SHOPIFY_SERVICE_ACCOUNT_TOKEN` — do not set it
alongside `SHOPIFY_APP_AUTOMATION_TOKEN` or `SHOPIFY_CLI_PARTNERS_TOKEN`, the
command fails if more than one is set.

Re-run `shopify app deploy --allow-updates` after **any** edit to
`shopify.app.toml` — editing the file alone changes nothing on Shopify's side.

## Still required before this is launch-ready

1. **Push `shopify.app.toml`** — `shopify app deploy --allow-updates`, see
   above. Needed before install/auth will work at all.
2. **Create the Managed Pricing plans** in the Dev Dashboard — `Free`,
   `Starter`, `Growth`, `Pro` (+ `… Annual`), names matching
   `app/plans.server.js` byte-for-byte. **The Free plan is mandatory** or a
   reviewer on a dev store hits an impassable pricing wall.
3. **Confirm `SHOPIFY_APP_HANDLE`** — set to the assumed `imagenius`. Verify
   against a real install URL (`/store/<store>/apps/<handle>/…`) once the app
   is installed anywhere; Shopify appends a numeric suffix on a name
   collision. A wrong handle 404s every pricing CTA.
4. **Install on a dev store and walk the app** — the embedded routes
   (optimizer, analytics, alt text, page speed, billing) need a real session
   and cannot be exercised from outside the Shopify iframe. Use the "Test API
   key" button on the Alt text page to confirm `OPENROUTER_API_KEY` reaches
   OpenRouter: an unfunded key still authenticates, so the feature silently
   degrades to a "&lt;product title&gt; - product image" fallback rather than
   erroring.
5. **Set `SUPPORT_EMAIL`** on the server — still unset.
6. **Decommission the old ImageAi Max deployment** on the Coolify box
   (`173.212.233.194`) once Imagenius is confirmed working — app, database,
   and the `imageaimax.onkra.online` DNS record.
