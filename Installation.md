# Installation

Flarehook is one Cloudflare Worker with a D1 database, and fits within the Workers free plan. For a step-by-step first setup, follow [Getting started](Getting-Started). This page is the reference for each part.

## Requirements

| To | You need |
|---|---|
| Deploy with the button | A Cloudflare account, a GitHub account, and `openssl` or another way to generate a random key |
| Deploy from your machine or run locally | A Cloudflare account, Node.js 22 or newer, pnpm (`corepack enable` installs the version pinned in `package.json`) and `openssl` |
| Use [email destinations](Email) | A domain on Cloudflare with Email Routing enabled |

## Deploy

Both ways give the same result: a Worker, a D1 database with the tables created, two cron triggers and the ingest rate limit. Afterwards, [set up sign-in](#after-deploying).

### Deploy to Cloudflare button

The button is in the [README](https://github.com/nypoet/flarehook#deploy). After you pick a Cloudflare account, it:

1. Copies the repository to your GitHub account, with the Worker and D1 database names you choose.
2. Creates the D1 database.
3. Asks for `CHANNEL_SECRET_KEY`. The field starts empty; paste the output of `openssl rand -base64 32` and keep a copy.
4. Builds and deploys with Workers Builds. Keep the build and deploy commands the setup page fills in.

Leave **Protect with Access** off and set up Access as described on [Authentication](Authentication#cloudflare-access). Flarehook needs `/ingest/` to bypass Access and needs `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` set. An Access application covering only the whole hostname blocks every webhook.

Each push to your copy deploys again. See [Updating a button install](#updating-a-button-install).

If the setup page hangs on "Loading dashboard...", see [Troubleshooting](Troubleshooting#deploy-to-cloudflare-button).

### Deploy from your machine

```sh
git clone https://github.com/nypoet/flarehook.git
cd flarehook
pnpm install
pnpm exec wrangler login
pnpm run deploy
openssl rand -base64 32 | pnpm exec wrangler secret put CHANNEL_SECRET_KEY
```

`pnpm run deploy` runs `vite build`, then `scripts/deploy.mjs`, which:

1. Finds the D1 database, or creates it (see [The D1 database](#the-d1-database)).
2. Applies new migrations to it.
3. Runs `wrangler deploy`, which also registers the [cron triggers](#scheduled-jobs) and the [rate limit](Limits-and-Hardening#built-in-rate-limit).

The `wrangler secret put` step is needed only once. `pnpm db:migrate:remote` still exists, but you do not need it.

### After deploying

1. Check that the Worker runs: `https://flarehook.example.workers.dev/api/health` returns `{"status":"ok"}`. Do this before setting up Access; afterwards this path requires sign-in too.
2. Set up sign-in. Until you do, the dashboard loads but every admin request fails. Use either:
   - **Cloudflare Access** (`AUTH_MODE` `access`, the default). The quickest way is the [setup command](Authentication#setup-command): `pnpm run setup:access -- --email you@example.com` with a Cloudflare API token.
   - **OpenID Connect** (`AUTH_MODE` `oidc`) with your own identity provider.

   Both are described on [Authentication](Authentication).

To use your own domain instead of `workers.dev`, see [FAQ: Can I use my own domain?](FAQ#can-i-use-my-own-domain).

## CHANNEL_SECRET_KEY

Destination settings (webhook URLs, bot tokens, API keys) are stored in D1 encrypted with AES-GCM, with a key derived from the `CHANNEL_SECRET_KEY` secret.

- Generate it with `openssl rand -base64 32`, and keep a copy. Stored destinations cannot be decrypted without it.
- It must be at least 32 characters. With a key that is missing, shorter, or the old example value `replace-me`, saving a destination fails with `CHANNEL_SECRET_KEY must be a random value of at least 32 characters. Generate one with: openssl rand -base64 32` (or `CHANNEL_SECRET_KEY is not set.`). The check only applies when saving: destinations saved earlier still decrypt and deliver.
- Changing it makes every existing destination unreadable. The **Destinations** page shows `Stored config cannot be decrypted. Check CHANNEL_SECRET_KEY.` and deliveries fail until you enter each destination's settings again. See [FAQ](FAQ#what-happens-if-i-change-channel_secret_key).
- If it is missing, every delivery fails with `CHANNEL_SECRET_KEY is not set.`

Set it in `.dev.vars` locally. On a deployed Worker, the button asks for it, `wrangler secret put` sets it, or you change it under [Variables and Secrets](#variables-and-secrets).

## Variables and secrets

Instance settings outside the Flarehook dashboard are Worker variables and secrets. They are not in `wrangler.jsonc`, so each deployment keeps its own.

| Name | Kind | Purpose |
|---|---|---|
| `CHANNEL_SECRET_KEY` | secret | Encrypts destination settings. Required. |
| `EMAIL_FROM` | variable | Default sender for [email](Email) destinations |
| `AUTH_MODE` | variable | `access` (default) or `oidc` |
| `ACCESS_TEAM_DOMAIN`, `ACCESS_AUD` | variables | [Cloudflare Access](Authentication#cloudflare-access) settings |
| `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_SCOPES`, `OIDC_GROUPS_CLAIM` | variables | [OpenID Connect](Authentication#openid-connect) settings |
| `ALLOWED_EMAILS`, `ALLOWED_GROUPS`, `OIDC_ALLOW_ANY_USER` | variables | Who may sign in with OpenID Connect |
| `OIDC_CLIENT_SECRET`, `SESSION_SECRET` | secrets | OpenID Connect client secret and session signing key |
| `DEV_BYPASS_AUTH` | `.dev.vars` only | Skips sign-in on `localhost` |

To set them:

1. In the Cloudflare dashboard, go to **Workers & Pages** → your Worker → **Settings** → **Variables and Secrets**.
2. Click **Add**.
3. Choose **Text** for variables or **Secret** for secrets, and enter the name and value.
4. Click **Deploy**. No rebuild is needed.

Secrets can also be set with `pnpm exec wrangler secret put <NAME>`.

`wrangler.jsonc` sets `"keep_vars": true`, so later deploys (from your machine, Workers Builds or the release workflow) keep these values. Unset variables use the code defaults: `AUTH_MODE` `access`, `OIDC_SCOPES` `openid email profile`, `OIDC_GROUPS_CLAIM` `groups`.

## The D1 database

`wrangler.jsonc` binds a D1 database as `DB` named `flarehook`, with no `database_id`, so the committed file has nothing account specific:

```jsonc
"d1_databases": [
  {
    "binding": "DB",
    "database_name": "flarehook",
    "migrations_dir": "migrations"
  }
]
```

`scripts/deploy.mjs` reads the build output, `dist/<worker>/wrangler.json`:

- If it has a `database_id`, that database is used.
- Otherwise the database is looked up by name and created if missing. Its ID is written into the build output only, not into `wrangler.jsonc`.

The name comes from `database_name`, or from the `D1_DATABASE_NAME` environment variable if set, for example for a [second instance](FAQ#can-i-run-more-than-one-flarehook).

To use a database you already have, add its ID to the entry in `wrangler.jsonc`:

```jsonc
{
  "binding": "DB",
  "database_name": "flarehook",
  "database_id": "<your database id>",
  "migrations_dir": "migrations"
}
```

`pnpm exec wrangler d1 list` shows your databases' names and IDs.

### Backups

D1 Time Travel keeps a point-in-time history (7 days on the Workers Free plan, 30 days on Workers Paid). For a file you keep yourself:

```sh
pnpm exec wrangler d1 export flarehook --remote --output flarehook-backup.sql
```

The export has sources (token hashes only), destinations (encrypted), rules, settings, alert state and the alert log. Restoring destinations from it needs the same `CHANNEL_SECRET_KEY`.

### Release workflow

`.github/workflows/deploy.yml` deploys the project's own instance when a GitHub release is published or when started manually. It installs dependencies, runs the tests, builds, then runs `node scripts/deploy.mjs`.

It needs two secrets in a GitHub environment named `production`:

| Secret | Value |
|---|---|
| `CLOUDFLARE_API_TOKEN` | An API token that can deploy Workers and manage D1 |
| `CLOUDFLARE_ACCOUNT_ID` | Your Cloudflare account ID |

The job only runs in `nypoet/flarehook`. In a fork or copy, change the `if:` condition on the `deploy` job.

## Using the dashboard

Open the Worker's URL and sign in.

| Page | Use it to |
|---|---|
| **Alert log** | Watch incoming alerts (refreshed every few seconds), filter by source, severity and result, and open an entry for its fingerprint, per-destination results and, if stored, the raw payload |
| **Sources** | Add sources and get their webhook URL and token. See [Sending webhooks](Sending-Webhooks#sources). |
| **Destinations** | Add destinations and send test alerts |
| **Routing rules** | Decide which alerts go where. See [Routing rules](Routing-Rules). |
| **Settings** | Time zone and alert log retention |

Everything is also available through the [admin API](Admin-API).

### Settings

| Setting | Default | Meaning |
|---|---|---|
| **Time zone** | `UTC` | IANA time zone for [quiet hours](Routing-Rules#quiet-hours), for example `Europe/Berlin` |
| **Keep alert log for (days)** | `30` | 1 to 365. The [daily cleanup](#scheduled-jobs) removes older entries. |

Sources, rules and settings are cached for up to 10 seconds per Worker instance. Changes apply at once on the instance that saved them and within 10 seconds everywhere else.

## Scheduled jobs

`wrangler.jsonc` declares two cron triggers, in UTC:

```jsonc
"triggers": { "crons": ["*/5 * * * *", "0 4 * * *"] }
```

**Every 5 minutes**, in order:

1. **Held flap alerts**: firing alerts held by [flap damping](Deduplication#flap-damping) are delivered once their cooldown has passed, unless a recovery cancelled them.
2. **Quiet hours digests**: queued alerts are sent once the rule's quiet window has ended. See [Digests](Routing-Rules#digests).
3. **Retries**: deliveries that failed with a timeout, network error, `429` or `5xx` are tried again. See [Retries](Troubleshooting#retries).

One run makes at most 30 outbound requests (the free plan allows 50). The rest waits for the next run.

**Daily at 04:00 UTC**, a cleanup removes:

| Data | When older than |
|---|---|
| Alert log entries | **Keep alert log for (days)** |
| Deduplication state for resolved and info alerts | The retention setting, at least 30 days |
| Deduplication state for firing alerts | 365 days, so a recovery is still recognized after a long outage |
| Digest queue rows | 7 days |
| Retry rows | 2 days |

State that still holds a flap alert waiting for delivery is never removed. Cron triggers do not run during `pnpm dev`.

## Run locally

```sh
git clone https://github.com/nypoet/flarehook.git
cd flarehook
pnpm install
cp .dev.vars.example .dev.vars
```

1. In `.dev.vars`, set `CHANNEL_SECRET_KEY` to a random value of at least 32 characters.
2. Uncomment `DEV_BYPASS_AUTH=true` to skip sign-in. It only works for `localhost`, `127.0.0.1` and `[::1]`. See [Authentication](Authentication#local-development).
3. Create the local database and start the dev server:

   ```sh
   pnpm db:migrate:local
   pnpm dev
   ```

4. Open the address Vite prints. Webhooks go to `/ingest/<source slug>` on the same address.

The local database is stored under `.wrangler/`. Do not commit `.dev.vars`.

## Updating

Check the [changelog](https://github.com/nypoet/flarehook/blob/main/CHANGELOG.md) first. Every deploy applies new database migrations automatically, whichever way you update. For example, v1.2.0 adds migration `0002`, which the deploy (`pnpm run deploy`, Workers Builds or the release workflow) applies for you.

### From your machine

```sh
git pull
pnpm install
pnpm run deploy
```

### Updating a button install

A Deploy to Cloudflare install is a copy of the repository in your GitHub account, and Workers Builds deploys every push to it. The **Update Flarehook** workflow updates the copy to the latest release in one commit, without any local git commands.

#### Add the workflow (copies made before v1.2.0)

Copies made from v1.2.0 on already have it; skip to [Run the update](#run-the-update). For an older copy, add it once:

1. Open [`.github/workflows/update-flarehook.yml`](https://github.com/nypoet/flarehook/blob/main/.github/workflows/update-flarehook.yml) in the Flarehook repository, click **Raw**, and copy the whole file.
2. Open your copy on GitHub. Click **Add file** → **Create new file**.
3. Name it `.github/workflows/update-flarehook.yml`. Typing `/` creates the folders.
4. Paste the contents and click **Commit changes**.

#### Run the update

1. In your copy on GitHub, open the **Actions** tab. If GitHub asks to enable workflows, enable them.
2. Click **Update Flarehook** in the sidebar.
3. Click **Run workflow**, then **Run workflow** again in the menu that opens.
4. Wait for the run to finish. It commits `Update Flarehook to vX.Y.Z` and pushes.
5. Workers Builds deploys the push and applies new migrations.

**Check:** the new deployment is listed under **Workers & Pages** → your Worker → **Deployments** (or in its build log), and the dashboard works. If the run log says `Already on vX.Y.Z or newer`, there is nothing to update.

#### Automatic updates

To update every day without clicking:

1. In your copy, go to **Settings** → **Secrets and variables** → **Actions**.
2. Open the **Variables** tab and click **New repository variable**.
3. Set **Name** to `FLAREHOOK_AUTO_UPDATE` and **Value** to `true`, then click **Add variable**.

The workflow then runs once a day and updates when there is a new release. Delete the variable to stop.

#### What the update keeps

| Kept from your copy | Replaced with the release |
|---|---|
| Worker `name`, `database_name` and `database_id` in `wrangler.jsonc` | Every other line of `wrangler.jsonc` |
| `name` in `package.json` | The rest of `package.json` |
| Everything in `.github/workflows` | Every other file |

Edits you made to other files are lost. The workflow never changes your copy's workflows, because GitHub does not let a workflow's token change them. To update `update-flarehook.yml` itself, repeat [Add the workflow](#add-the-workflow-copies-made-before-v120) and replace the file's contents.

#### Without the workflow

The same update can run from a clone of your copy. The working tree must be clean:

```sh
git clone https://github.com/<your account>/<your copy>.git
cd <your copy>
git remote add upstream https://github.com/nypoet/flarehook.git
git fetch --tags upstream
latest=$(git tag --list 'v*' --sort=-v:refname | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | head -n 1)
git show "$latest:scripts/update-from-upstream.mjs" > /tmp/update-from-upstream.mjs
node /tmp/update-from-upstream.mjs
```

It commits and pushes like the workflow.
