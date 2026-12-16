# Installation

Flarehook runs as a single Cloudflare Worker with a D1 database. It fits within the Workers free plan.

## Requirements

- A Cloudflare account
- Node.js 22 or newer
- pnpm (the repository pins the version in `package.json`; `corepack enable` installs the matching one)
- `openssl` or another way to generate a random key

Node.js, pnpm and `openssl` are needed to run Flarehook locally or deploy from your machine. With the [Deploy to Cloudflare button](#deploy-to-cloudflare-button) you need a Cloudflare account, a GitHub account and a way to generate the key.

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

Before starting, edit `.dev.vars`:

- Set `CHANNEL_SECRET_KEY` to a random value of at least 32 characters (see [below](#channel_secret_key)).
- Uncomment `DEV_BYPASS_AUTH=true` to skip the dashboard sign-in while developing.

Do not commit `.dev.vars`.

`pnpm db:migrate:local` applies the migrations in `migrations/` to a local D1 database stored under `.wrangler/`. `pnpm dev` starts Vite with the Worker running in the local Workers runtime. Open the local address Vite prints to use the dashboard. The ingest endpoint is at `/ingest/<source slug>` on the same address.

`DEV_BYPASS_AUTH=true` skips the dashboard sign-in for requests to `localhost`, `127.0.0.1` or `[::1]`. It has no effect on any other host. It is commented out in `.dev.vars.example`, so sign-in is required until you uncomment it. See [Authentication](Authentication#local-development).

## Deploy

There are two ways to deploy: the Deploy to Cloudflare button, or from your machine with Wrangler. Both end with the same Worker, D1 database and cron triggers. In both cases you then set up sign-in (see [After deploying](#after-deploying)).

### Deploy to Cloudflare button

The README has a **Deploy to Cloudflare** button. The setup page asks you to pick a Cloudflare account, then:

1. Copies the Flarehook repository to your GitHub account. You choose the Worker name and the D1 database name.
2. Creates the D1 database.
3. Asks for `CHANNEL_SECRET_KEY`. The field starts empty. Paste the output of `openssl rand -base64 32` and keep a copy (see [CHANNEL_SECRET_KEY](#channel_secret_key)).
4. Builds and deploys the Worker with Workers Builds, using the project's build and deploy commands. Keep the commands the setup page fills in.

Leave the setup page's **Protect with Access** option off, and set up Access afterwards as described on the [Authentication](Authentication) page. Flarehook needs the `/ingest/` path to bypass Access so webhooks can reach it, and it needs `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` set. An Access application that only covers the whole hostname blocks every webhook.

Your copy of the repository is connected to the Worker through Workers Builds, so pushes to it deploy again. See [Updating a button install](#updating-a-button-install).

If the setup page hangs on "Loading dashboard...", see [Troubleshooting](Troubleshooting#deploy-to-cloudflare-button).

### Deploy from your machine

```sh
pnpm exec wrangler login
pnpm run deploy
openssl rand -base64 32 | pnpm exec wrangler secret put CHANNEL_SECRET_KEY
```

What each step does:

1. `wrangler login` authorizes Wrangler against your Cloudflare account.
2. `pnpm run deploy` runs `vite build` and then `scripts/deploy.mjs`, which:
   - finds the D1 database, or creates it if it does not exist (see [The D1 database](#the-d1-database)),
   - applies the database migrations to the remote database,
   - runs `wrangler deploy`, which also registers the two cron triggers for the [scheduled jobs](#scheduled-jobs) and the ingest [rate limit](Limits-and-Hardening#built-in-rate-limit).
3. `wrangler secret put CHANNEL_SECRET_KEY` stores the encryption key as a Worker secret. Only needed once.

You do not need to apply migrations separately. `pnpm db:migrate:remote` (`wrangler d1 migrations apply DB --remote`) still exists and is harmless to run; Wrangler only applies migrations that have not run yet.

### After deploying

Set up sign-in for the dashboard and admin API. Until you do, the dashboard loads but every admin request fails. Choose one:

- **Cloudflare Access** (`AUTH_MODE` set to `access`, the default): put the hostname behind an Access application and set `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD`.
- **OpenID Connect** (`AUTH_MODE` set to `oidc`): sign in through your own identity provider, such as Authentik, Authelia, Keycloak, Pocket ID or Google.

Both are described on the [Authentication](Authentication) page.

The deploy output shows the Worker's URL, for example `https://flarehook.example.workers.dev`. To check that it is running:

```sh
curl https://flarehook.example.workers.dev/api/health
```

```json
{"status":"ok"}
```

To serve Flarehook on your own domain instead of `workers.dev`, add a custom domain to the Worker in the Cloudflare dashboard. A custom domain is also needed for [WAF rate limiting rules](Limits-and-Hardening#waf-rate-limiting-rule).

## CHANNEL_SECRET_KEY

Destination settings (webhook URLs, bot tokens, API keys) are stored in D1 encrypted with AES-GCM. The encryption key is derived from the `CHANNEL_SECRET_KEY` secret.

- Generate it with `openssl rand -base64 32`.
- It must be at least 32 characters long. Flarehook refuses to save a destination when the key is missing, shorter than 32 characters or the old example value `replace-me`. The dashboard then shows `CHANNEL_SECRET_KEY must be a random value of at least 32 characters. Generate one with: openssl rand -base64 32` (or `CHANNEL_SECRET_KEY is not set.`), and nothing is saved. The check only applies when saving: destinations saved earlier with a shorter key still decrypt and deliver. Editing one of them fails until you set a longer key, and a new key means entering every destination's settings again (see the next point).
- Keep a copy somewhere safe. Stored destination settings cannot be decrypted without it.
- Changing it makes every existing destination fail to decrypt. The **Destinations** page then shows `Stored config cannot be decrypted. Check CHANNEL_SECRET_KEY.` for each one, and deliveries to them fail until you edit them and enter their settings again.
- If the secret is missing, every delivery fails with `CHANNEL_SECRET_KEY is not set.`

For local development, set it in `.dev.vars`. For a deployed Worker, the Deploy to Cloudflare button asks for it, or you set it with `wrangler secret put`. It can also be changed later in the Worker's **Variables and Secrets** settings.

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

`scripts/deploy.mjs` (run by `pnpm run deploy` and by the release workflow) works on the build output, `dist/<worker>/wrangler.json`:

- If the build output has a `database_id`, for example because you pinned one in `wrangler.jsonc`, that database is used.
- Otherwise the database is looked up by name in your account and created if it does not exist. Its ID is written into the build output only. The committed `wrangler.jsonc` is not changed.

The name is `database_name` from the config (`flarehook`). Set the `D1_DATABASE_NAME` environment variable when running the script to use another name, for example for a [second instance](FAQ#can-i-run-more-than-one-flarehook).

The script then applies migrations to that database and deploys.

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

### Backups

D1 keeps a point-in-time history of your database (Time Travel). For a file you can keep yourself, export the database:

```sh
pnpm exec wrangler d1 export flarehook --remote --output flarehook-backup.sql
```

The export contains sources (token hashes only), destinations (encrypted with `CHANNEL_SECRET_KEY`), routing rules, settings, alert state and the alert log. To restore destinations from it you also need the same `CHANNEL_SECRET_KEY`.

### Release workflow

`.github/workflows/deploy.yml` is the workflow used for the project's own deployment. It runs when a GitHub release is published, or when started manually. It installs dependencies, runs the tests, builds the project and then runs `node scripts/deploy.mjs`, the same script `pnpm run deploy` uses.

The workflow needs two secrets in a GitHub environment named `production`:

| Secret | Value |
|---|---|
| `CLOUDFLARE_API_TOKEN` | An API token that can deploy Workers and manage D1 |
| `CLOUDFLARE_ACCOUNT_ID` | Your Cloudflare account ID |

The job only runs in the `nypoet/flarehook` repository. In a fork or copy, change the `if:` condition on the `deploy` job to your repository name.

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

`wrangler.jsonc` sets `"keep_vars": true`, so `pnpm run deploy`, Workers Builds deploys from a button install and the release workflow keep the variables you set in the dashboard. Variables you leave unset use the defaults in the code: `AUTH_MODE` is `access`, `OIDC_SCOPES` is `openid email profile` and `OIDC_GROUPS_CLAIM` is `groups`. The authentication settings are explained on the [Authentication](Authentication) page.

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

### From your machine

```sh
git pull
pnpm install
pnpm run deploy
```

`pnpm run deploy` applies any new migrations before deploying. Wrangler only applies migrations that have not run yet.

Check the [changelog](https://github.com/nypoet/flarehook/blob/main/CHANGELOG.md) before updating.

### Updating a button install

The Deploy to Cloudflare button creates a copy of the repository in your GitHub account, not a fork, so GitHub's **Sync fork** button is not available. The copy starts with a single commit (`source repo import`) that shares no history with the upstream repository. It is identical to upstream except for a few lines the setup page changed:

- in `wrangler.jsonc`: the Worker `name`, the `database_name`, and an added `database_id`,
- in `package.json`: the `name`.

Workers Builds deploys your copy whenever you push to it, so to update, merge the upstream changes into your copy and push.

#### First update

```sh
git clone https://github.com/<your account>/<your copy>.git
cd <your copy>
git remote add upstream https://github.com/nypoet/flarehook.git
git fetch upstream
git merge upstream/main --allow-unrelated-histories
```

Because the histories are unrelated, expect conflicts in `wrangler.jsonc`, `package.json` and any file that changed upstream since your copy was made. Take the upstream version of everything:

```sh
git checkout --theirs .
```

Then open `wrangler.jsonc` and put back your own values for the Worker `name` and, in the `d1_databases` entry, `database_name` and `database_id`. The `name` in `package.json` is cosmetic and can stay as upstream has it.

The database lines matter. Without a `database_id`, the deploy looks up a database named `flarehook` and creates one if it does not exist, so your instance would start again with an empty database. `pnpm exec wrangler d1 list` shows your database's name and ID if you no longer have them.

Commit and push:

```sh
git add -A
git commit -m "Merge upstream Flarehook"
git push
```

The push starts a new build and deploy, and `scripts/deploy.mjs` applies any new migrations.

#### Later updates

After the first merge your copy shares history with upstream, so this is enough:

```sh
git fetch upstream
git merge upstream/main
git push
```

Conflicts only happen if upstream changes the same lines you kept, such as the database entry in `wrangler.jsonc`. Keep your values there.
