# Secrets and deploys

Each value lives in exactly one place, and copies are written only by tools.

| Where | What | Who changes it |
| --- | --- | --- |
| `.env.schema` files (committed) | Public values: `APP_ENV`, PostHog key and host | Pull request |
| Bitwarden vault, Secure Note `my-stuff` | The master copy of every secret, as custom fields | You |
| Cloudflare Workers Builds, build variables of `portfolio` | Deploy copy of the Spotify secrets | You, after changing the vault |
| Cloudflare Worker secrets | Runtime copy, uploaded by `varlock-wrangler deploy` | Workers Builds only |

GitHub holds no secrets. CI only lints, type-checks and builds, and the secrets are optional outside production.

## Which secrets exist

Only `www` (Worker `portfolio`) has secrets: `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET` and `SPOTIFY_REFRESH_TOKEN`. `cv` and `playground` have none.

## How varlock resolves a secret

`apps/www/.env.schema` reads each one with `bwp($BW_ITEM_PRODUCTION, field="…")`, guarded by `if(not($VARLOCK_IS_CI), …)`:

- **Locally**, varlock reads the vault through the `bw` CLI. The first time it asks for your master password, then caches the session (`bw login` once per machine, EU server).
- **In Workers Builds** (`WORKERS_CI` is set), the build variables are already in the environment, and varlock never runs a resolver for a key the environment sets. `@required=forEnv(production)` makes the deploy fail if one is missing.
- **In GitHub CI** there is neither, so the values stay empty.

`turbo.json` passes `CI`, `GITHUB_ACTIONS`, `WORKERS_CI` and `SPOTIFY_*` through its strict env mode, so varlock sees them inside turbo tasks.

## Deploys

Every Worker deploys from Cloudflare Workers Builds on a push to `main`, running the app's `deploy` script (`varlock-wrangler deploy`). Sensitive values become Worker secrets, the rest become plain-text vars.

## Changing a secret

1. Edit the custom field on the `my-stuff` Secure Note.
2. Paste the same value into the `portfolio` Worker: dashboard → Workers → portfolio → Settings → Build → Variables and secrets.
3. Retry the latest build, or push to `main`.

## Re-authorizing Spotify

Refresh tokens expire 6 months after authorization. Expiry shows up as `400 invalid_grant`; the site then shows "Spotify re-authorization needed".

1. Open the authorize URL with `redirect_uri=http://127.0.0.1:3000/callback` (it must match the Spotify dashboard entry and `apps/www/src/app/utils/get-refresh-token.mjs`) and the scopes `user-read-currently-playing user-read-recently-played`.
2. Copy `code` from the address bar after the redirect (the 404 at `/callback` is expected).
3. Within about 10 minutes, from `apps/www`: `CLIENT_ID=… CLIENT_SECRET=… AUTH_CODE=… node src/app/utils/get-refresh-token.mjs`
4. Update `SPOTIFY_REFRESH_TOKEN` as in "Changing a secret".
