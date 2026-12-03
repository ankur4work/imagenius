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

- **Source:** GitHub repo (rename of `ankur4work/imageAiMax` — see README for
  the new name/URL once renamed), branch `main`, built from the Dockerfile on
  the server itself (`docker compose build`).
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
`SHOPIFY_APP_HANDLE`, `DATABASE_URL`, `OPENAI_API_KEY`, `SUPPORT_EMAIL`.

Keep secrets out of the Dockerfile's build stage — `prisma generate` reads only
`schema.prisma` and `react-router build` bundles without executing server
modules, so nothing needs them as build ARGs, and a build ARG persists in
image layer history.

## Shopify app config — not yet pushed

`shopify.app.toml` still carries the **old ImageAi Max `client_id`**
(`a12b8d4f0dedb95d87db44f6150b17f7`) as a placeholder. Once the Imagenius app
is created in the Partner/Dev Dashboard (new app identity, new client_id —
recommended for a real rebrand rather than renaming the existing app record),
update `client_id` and `application_url`/URLs here, then push:

```bash
export SHOPIFY_APP_AUTOMATION_TOKEN=<app automation token>
shopify app deploy --allow-updates
```

Editing the TOML alone changes nothing on Shopify's side — it only takes
effect after that command runs.

## Still required before this is launch-ready

1. **Shopify app credentials** — `SHOPIFY_API_KEY`/`SHOPIFY_API_SECRET` for the
   Imagenius app, to be supplied by the user and set on the server.
2. **DNS** — point `imagenius.site` (A record) at `77.216.183.80`.
3. **Create the Managed Pricing plans** in the Dev Dashboard — `Free`,
   `Starter`, `Growth`, `Pro` (+ `… Annual`), names matching
   `app/plans.server.js` byte-for-byte. **The Free plan is mandatory** or a
   reviewer on a dev store hits an impassable pricing wall.
4. **Confirm `SHOPIFY_APP_HANDLE`** — set to the assumed `imagenius`. Verify
   against a real install URL (`/store/<store>/apps/<handle>/…`) once the app
   is installed anywhere; Shopify appends a numeric suffix on a name
   collision. A wrong handle 404s every pricing CTA.
5. **Install on a dev store and walk the app** — the embedded routes
   (optimizer, analytics, alt text, page speed, billing) need a real session
   and cannot be exercised from outside the Shopify iframe. Use the "Test API
   key" button on the Alt text page to confirm `OPENAI_API_KEY` reaches
   OpenAI: an unfunded key still authenticates, so the feature silently
   degrades to a "&lt;product title&gt; - product image" fallback rather than
   erroring.
6. **Decommission the old ImageAi Max deployment** on the Coolify box
   (`173.212.233.194`) once Imagenius is confirmed working — app, database,
   and the `imageaimax.onkra.online` DNS record.
