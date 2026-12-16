# Installation

Flarehook runs as a single Cloudflare Worker with a D1 database. It fits within the Workers free plan.

## Requirements

- A Cloudflare account
- Node.js 22 or newer
- pnpm (the repository pins the version in `package.json`; `corepack enable` installs the matching one)
- `openssl` or another way to generate a random key

For [email destinations](Email) you also need a domain on Cloudflare with Email Routing enabled.

## Get the code

```sh
git clone https://github.com/nypoet/flarehook.git
cd flarehook
pnpm install
```

## Run locally

```sh
cp .dev.vars.example .dev.vars
pnpm db:migrate:local
pnpm dev
```

Edit `.dev.vars` before starting and set `CHANNEL_SECRET_KEY` to a random value (see [below](#channel_secret_key)). Do not commit this file.

`pnpm db:migrate:local` applies the migrations in `migrations/` to a local D1 database stored under `.wrangler/`. `pnpm dev` starts Vite with the Worker running in the local Workers runtime. Open the local address Vite prints to use the dashboard. The ingest endpoint is at `/ingest/<source slug>` on the same address.

The example `.dev.vars` sets `DEV_BYPASS_AUTH=true`, which skips the dashboard sign-in for requests to `localhost`, `127.0.0.1` or `[::1]`. It has no effect on any other host. See [Authentication](Authentication#local-development).

## Deploy

```sh
pnpm exec wrangler login
pnpm run deploy
pnpm exec wrangler d1 migrations apply DB --remote
openssl rand -base64 32 | pnpm exec wrangler secret put CHANNEL_SECRET_KEY
```

What each step does:

1. `wrangler login` authorizes Wrangler against your Cloudflare account.
2. `pnpm run deploy` builds the project and runs `wrangler deploy`. On the first deploy, Wrangler creates the D1 database (see [The D1 database](#the-d1-database)). The deploy also registers the two cron triggers for the [scheduled jobs](#scheduled-jobs) and the ingest [rate limit](Limits-and-Hardening#built-in-rate-limit).
3. `wrangler d1 migrations apply DB --remote` creates the tables in the remote database. `pnpm db:migrate:remote` runs the same command. Run it again after updating Flarehook if the update adds migrations.
4. `wrangler secret put CHANNEL_SECRET_KEY` stores the encryption key as a Worker secret.

Then set up sign-in for the dashboard and admin API. Until you do, the dashboard loads but every admin request fails. Choose one:

- **Cloudflare Access** (`AUTH_MODE` set to `access`, the default): put the hostname behind an Access application and set `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD`.
- **OpenID Connect** (`AUTH_MODE` set to `oidc`): sign in through your own identity provider, such as Authentik, Authelia, Keycloak, Pocket ID or Google.

Both are described on the [Authentication](Authentication) page.

Wrangler prints the Worker's URL, for example `https://flarehook.example.workers.dev`. To check that it is running:

```sh
curl https://flarehook.example.workers.dev/api/health
```

```json
{"status":"ok"}
```

## CHANNEL_SECRET_KEY

Destination settings (webhook URLs, bot tokens, API keys) are stored in D1 encrypted with AES-GCM. The encryption key is derived from the `CHANNEL_SECRET_KEY` secret.

- Generate it with `openssl rand -base64 32`.
- Keep a copy somewhere safe. Stored destination settings cannot be decrypted without it.
- Changing it makes every existing destination fail to decrypt. The **Destinations** page then shows `Stored config cannot be decrypted. Check CHANNEL_SECRET_KEY.` for each one, and deliveries to them fail until you edit them and enter their settings again.
- If the secret is missing, every delivery fails with `CHANNEL_SECRET_KEY is not configured`.

For local development, set it in `.dev.vars`. For a deployed Worker, set it with `wrangler secret put`.

## The D1 database

`wrangler.jsonc` binds a D1 database as `DB` with the name `flarehook`. It deliberately has no `database_id`, so the committed file contains nothing account specific.

```jsonc
"d1_databases": [
  {
    "binding": "DB",
    "database_name": "flarehook",
    "migrations_dir": "migrations"
  }
]
```

When you deploy from your machine, Wrangler provisions the database on the first deploy.

### Using an existing database

To bind a database you already have, add its ID to the `d1_databases` entry in your copy of `wrangler.jsonc`:

```jsonc
{
  "binding": "DB",
  "database_name": "flarehook",
  "database_id": "<your database id>",
  "migrations_dir": "migrations"
}
```

`pnpm exec wrangler d1 list` shows the names and IDs of your databases.

### Release workflow

`.github/workflows/deploy.yml` deploys when a GitHub release is published, or when run manually. It:

1. Installs dependencies, runs the tests and builds the project.
2. Runs `scripts/resolve-d1.mjs`, which looks up the D1 database by name, creates it if it does not exist, and writes its ID into the build output (`dist/<worker>/wrangler.json`). The committed `wrangler.jsonc` is not changed.
3. Applies migrations to the remote database.
4. Deploys with the generated config.

The script uses the `database_name` from the config. If the `D1_DATABASE_NAME` environment variable is set when the script runs, that name is used instead.

The workflow needs two secrets in a GitHub environment named `production`:

| Secret | Value |
|---|---|
| `CLOUDFLARE_API_TOKEN` | An API token that can deploy Workers and manage D1 |
| `CLOUDFLARE_ACCOUNT_ID` | Your Cloudflare account ID |

The job only runs in the `nypoet/flarehook` repository. In a fork, change the `if:` condition on the `deploy` job to your repository name.

## Email settings

The [email destination](Email) sends through Cloudflare Email Routing using the `EMAIL` binding declared in `wrangler.jsonc`:

```jsonc
"send_email": [{ "name": "EMAIL" }],
```

`EMAIL_FROM` is the default sender address for email destinations. A destination can override it with its own `from` field. If neither is set, email deliveries fail with `No sender address: set EMAIL_FROM or the destination's from`.

Email Routing has two requirements:

- The sender address must be on a domain that uses Cloudflare Email Routing.
- Every recipient must be a verified destination address in Email Routing for that domain. Add and verify the address in the Cloudflare dashboard under your domain's Email Routing settings before using it.

Set `EMAIL_FROM` as a **Text** variable in **Workers & Pages → flarehook → Settings → Variables and Secrets** in the Cloudflare dashboard, for example `alerts@example.com`. No new deploy is needed.

## Variables and secrets

Instance settings that are not managed in the Flarehook dashboard are Worker variables and secrets. They are not part of `wrangler.jsonc`, so each deployment keeps its own values.

| Name | Kind | Purpose |
|---|---|---|
| `CHANNEL_SECRET_KEY` | secret | Encrypts destination settings. Required. |
| `EMAIL_FROM` | variable | Default sender for [email](Email) destinations |
| `AUTH_MODE` | variable | `access` (default) or `oidc` |
| `ACCESS_TEAM_DOMAIN`, `ACCESS_AUD` | variables | Cloudflare Access settings |
| `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_SCOPES`, `OIDC_GROUPS_CLAIM` | variables | OpenID Connect settings |
| `ALLOWED_EMAILS`, `ALLOWED_GROUPS`, `OIDC_ALLOW_ANY_USER` | variables | Who may sign in with OpenID Connect |
| `OIDC_CLIENT_SECRET`, `SESSION_SECRET` | secrets | OpenID Connect client secret and session signing key |
| `DEV_BYPASS_AUTH` | `.dev.vars` only | Skips sign-in on `localhost` |

Set variables as **Text** variables in **Workers & Pages → flarehook → Settings → Variables and Secrets** in the Cloudflare dashboard. Set secrets there as **Secret**, or with `pnpm exec wrangler secret put <NAME>`. Changes take effect without a new deploy.

`wrangler.jsonc` sets `"keep_vars": true`, so `pnpm run deploy` and the release workflow keep the variables you set in the dashboard. Variables you leave unset use the defaults in the code: `AUTH_MODE` is `access`, `OIDC_SCOPES` is `openid email profile` and `OIDC_GROUPS_CLAIM` is `groups`. The authentication settings are explained on the [Authentication](Authentication) page.

## Using the dashboard

Open the Worker's URL in a browser and sign in. The dashboard has five pages:

| Page | Use it to |
|---|---|
| **Alert log** | Watch incoming alerts. New entries appear every few seconds while the tab is open. Filter by source, severity and result, and open an entry to see its fingerprint, per-destination results and, if stored, the raw payload. |
| **Sources** | Add sources and get their webhook URL and token. See [Sending webhooks](Sending-Webhooks#sources). |
| **Destinations** | Add destinations and send test alerts. See the destination pages, such as [Discord](Discord). |
| **Routing rules** | Decide which alerts go where. See [Routing rules](Routing-Rules). |
| **Settings** | Set the time zone and the alert log retention. |

Everything the dashboard does is also available through the [admin API](Admin-API).

### Settings

| Setting | Default | Meaning |
|---|---|---|
| **Time zone** | `UTC` | IANA time zone used for [quiet hours](Routing-Rules#quiet-hours), for example `Europe/Berlin`. The dashboard only accepts valid names. |
| **Keep alert log for (days)** | `30` | How many days of alert history to keep, from 1 to 365. The [daily cleanup](#scheduled-jobs) removes older log entries. |

Flarehook caches sources, rules and settings for up to 10 seconds per Worker instance. Changes made in the dashboard apply at once on the instance that saved them, and within 10 seconds everywhere else.

## Scheduled jobs

`wrangler.jsonc` declares two cron triggers:

```jsonc
"triggers": { "crons": ["*/5 * * * *", "0 4 * * *"] }
```

Wrangler creates them on deploy, and they appear in the Worker's settings in the Cloudflare dashboard. Times are in UTC.

**Every 5 minutes**, in this order:

1. **Held flap alerts.** Firing alerts held back by [flap damping](Deduplication#flap-damping) are delivered once their cooldown has passed, unless a recovery cancelled them in the meantime.
2. **Quiet hours digests.** Alerts queued during quiet hours are sent once the rule's quiet window has ended. See [Digests](Routing-Rules#digests).
3. **Retries.** Deliveries that failed with a timeout, a network error, `429` or a `5xx` response are tried again. See [Retries](Troubleshooting#retries).

One run makes at most 30 outbound requests, to stay well below the Workers Free plan's 50 subrequests per invocation. Work that does not fit waits for the next run.

**Daily at 04:00 UTC**, a cleanup removes:

| Data | Removed when older than |
|---|---|
| Alert log entries | The **Keep alert log for (days)** setting |
| Deduplication state for resolved and info alerts | The retention setting, but at least 30 days |
| Deduplication state for firing alerts | 365 days, so a recovery is still recognized after a long outage |
| Digest queue rows | 7 days |
| Retry rows | 2 days |

State that still holds a flap alert waiting for delivery is never removed.

Cron triggers do not run during `pnpm dev`.

## Updating

```sh
git pull
pnpm install
pnpm run deploy
pnpm exec wrangler d1 migrations apply DB --remote
```

Wrangler only applies migrations that have not run yet.
