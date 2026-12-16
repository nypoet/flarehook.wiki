# Getting started

This guide takes you from nothing to a test alert in Discord. It uses Cloudflare Access for sign-in, Uptime Kuma as the source and a Discord channel as the destination. Other choices are covered on the pages linked at the end.

## 1. Before you start

You need:

- A Cloudflare account.
- A GitHub account, for the Deploy to Cloudflare button.
- A way to run `openssl rand -base64 32`, to generate the encryption key.
- A Discord server where you can manage webhooks, and Uptime Kuma (or any service from the [Sources](Home#sources) list) that can reach the internet.

## 2. Deploy

1. Generate the encryption key and save it in your password manager:

   ```sh
   openssl rand -base64 32
   ```

2. Click the **Deploy to Cloudflare** button in the [README](https://github.com/nypoet/flarehook#deploy).
3. Pick your Cloudflare account and connect GitHub.
4. Keep the suggested names, or choose your own Worker and database names.
5. Paste the key into **CHANNEL_SECRET_KEY**.
6. Leave **Protect with Access** off. You set up Access in the next section.
7. Deploy, and wait for the build to finish.

To deploy from your machine instead, see [Installation](Installation#deploy-from-your-machine).

Your Flarehook address is listed in the Cloudflare dashboard under **Workers & Pages** → your Worker → **Settings** → **Domains & Routes**. It looks like `https://flarehook.example.workers.dev`. This guide uses that placeholder.

**Check:** `https://flarehook.example.workers.dev/api/health` shows `{"status":"ok"}`. (After the next section, this address requires sign-in like the rest of the dashboard.)

## 3. Secure the dashboard with Cloudflare Access

Until this section is done, the dashboard only shows an error about Cloudflare Access. Choose one option:

- **Option 1** sets up Access with one command. It needs a terminal with Node.js 22 or newer and pnpm.
- **Option 2** does the same by hand in the Cloudflare dashboard, in about ten minutes.

To use your own identity provider instead of Access, follow [Authentication: OpenID Connect](Authentication#openid-connect) and skip to step 4.

### Option 1 (recommended): run the setup command

1. Open Zero Trust once in the Cloudflare dashboard (click **Zero Trust** in the sidebar), so your team exists.
2. Create an API token: **My Profile** → **API Tokens** → **Create Token** → **Create Custom Token**. Give it these account permissions:

   | Permission | Access |
   |---|---|
   | **Access: Apps and Policies** | **Edit** |
   | **Access: Organizations, Identity Providers, and Groups** | **Read** |
   | **Workers Scripts** | **Edit** |

3. Save the token in a file only you can read, and paste the token into it:

   ```sh
   mkdir -p ~/.config/flarehook
   install -m 600 /dev/null ~/.config/flarehook/cf-token
   ```

4. Get the code, if you do not have it yet. With the button, clone your own copy; otherwise clone `https://github.com/nypoet/flarehook.git`.

   ```sh
   git clone https://github.com/<your account>/<your copy>.git
   cd <your copy>
   pnpm install
   ```

5. See what the command would do:

   ```sh
   CLOUDFLARE_API_TOKEN="$(cat ~/.config/flarehook/cf-token)" pnpm run setup:access -- --email you@example.com --dry-run
   ```

6. Run it again without `--dry-run`. It prints `Done.` and the address to open.

If the token can see more than one account, the command lists them; set `CLOUDFLARE_ACCOUNT_ID` to one of the IDs and run it again. The Worker name comes from `wrangler.jsonc`; pass `--worker <name>` if yours differs, and `--hostname <host>` for a custom domain. Other options are on [Authentication](Authentication#setup-command). Delete the token in **API Tokens** afterwards if you will not rerun the command.

### Option 2: set it up in the dashboard

Do the three parts below in order, and do not skip any step.

#### Your address

You need your Flarehook address from step 2, for example `https://flarehook.example.workers.dev`. Cloudflare asks for it in three parts. Write yours down before you start:

| Part | What it is | Example |
|---|---|---|
| **Subdomain** | Everything before the first dot, without `https://` | `flarehook` |
| **Domain** | Everything after the first dot | `example.workers.dev` |
| **Path** | Depends on the application, given below | |

#### Part A: protect the dashboard

This application makes everyone sign in before they can open Flarehook, and lets only your email address in.

1. Open the Cloudflare dashboard and click **Zero Trust** in the left sidebar.
2. In the Zero Trust sidebar, click **Access controls** → **Applications**.
3. Click **Create new application**.
4. Choose **Self-hosted and private**.
5. Fill in the application:

   | Field | Enter |
   |---|---|
   | **Application name** | `Flarehook` |
   | **Subdomain** | your subdomain, for example `flarehook` |
   | **Domain** | your domain, for example `example.workers.dev` |
   | **Path** | leave empty |

   A public hostname box is usually already shown. If it is not, click **Add public hostname** first.
6. In the policies section, click **Create new policy**. A **Create new policy** window opens.
7. Fill in the policy:

   | Field | Enter |
   |---|---|
   | **Policy Name** | `Flarehook owner` |
   | **Action** | **Allow** |
   | **Include** → **Selector is...** | **Emails** |
   | Value (the box next to **Emails**) | the email address you use with Cloudflare |

   Leave everything under **Additional settings** as it is.
8. Click **Save policy**. The window closes and **Flarehook owner** is listed on the application.
9. Leave the other settings (login methods, session duration) as they are, and save the application.

**Check:** **Flarehook** is listed under **Access controls** → **Applications**.

#### Part B: let webhooks through

Without this application, Access also blocks your services, and no alert ever reaches Flarehook.

1. Go back to **Access controls** → **Applications** and click **Create new application** again.
2. Choose **Self-hosted and private**.
3. Fill in the application:

   | Field | Enter |
   |---|---|
   | **Application name** | `Flarehook webhooks` |
   | **Subdomain** | the same subdomain as in Part A |
   | **Domain** | the same domain as in Part A |
   | **Path** | `ingest/` |

4. Click **Create new policy** and fill in:

   | Field | Enter |
   |---|---|
   | **Policy Name** | `Flarehook webhooks` |
   | **Action** | **Bypass** |
   | **Include** → **Selector is...** | **Everyone** |

5. Click **Save policy**, then save the application.

This is safe: every webhook still needs its source's token, which Flarehook checks itself.

**Check:** **Access controls** → **Applications** lists both **Flarehook** and **Flarehook webhooks**.

#### Part C: connect Flarehook to Access

Flarehook needs two values to check that a sign-in really came from your Access application.

1. In **Access controls** → **Applications**, open **Flarehook** (the application from Part A, not **Flarehook webhooks**) to edit it.
2. Open **Additional settings**, find **AUD tag**, and copy the **Application Audience (AUD) Tag**. It is a long string of letters and numbers.

   Copy it from here only. The Worker's own settings page can show an AUD tag too, but it belongs to a different application and sign-in fails with it.
3. In the Zero Trust sidebar, click **Settings**. Your team domain is shown there, for example `myteam.cloudflareaccess.com`. Copy it.
4. Leave Zero Trust. In the main Cloudflare dashboard, go to **Workers & Pages** → your Flarehook Worker → **Settings** → **Variables and Secrets**.
5. Click **Add**, set the type to **Text**, and add:

   | Variable name | Value |
   |---|---|
   | `ACCESS_TEAM_DOMAIN` | your team domain, for example `myteam.cloudflareaccess.com` |

6. Click **Add** again and add:

   | Variable name | Value |
   |---|---|
   | `ACCESS_AUD` | the AUD tag from step 2 |

7. Click **Deploy**. The variables do nothing until you do.

### Check

- Open your Flarehook address in a private browser window. Cloudflare asks you to sign in, by default with a code sent to your email. After signing in, you see the Flarehook **Alert log**.
- Run this command (with your address). It must return `{"error":"unauthorized"}`. If it returns a web page or a redirect instead, the `ingest/` application is missing or wrong: run the command again, or check Part B.

  ```sh
  curl -X POST https://flarehook.example.workers.dev/ingest/test
  ```

Changes can take a minute to apply. If you see a message about the Access token instead of the dashboard, it says which value is wrong. See [Authentication: Checking the setup](Authentication#checking-the-setup).

## 4. Add a source

1. In the Flarehook dashboard, open **Sources** and click **Add source**.
2. Set **Name** to `Uptime Kuma`, **Slug** to `kuma` and **Type** to **Uptime Kuma**.
3. Click **Create**.
4. Copy the **Webhook URL** and the **Token**. The token is shown only once.
5. Click **Done**.

**Check:** the source appears on the **Sources** page.

## 5. Add a destination

1. In Discord, open the channel's settings, go to **Integrations** → **Webhooks**, click **New Webhook**, then **Copy Webhook URL**.
2. In the Flarehook dashboard, open **Destinations** and click **Add destination**.
3. Set **Name** to `Discord`, **Type** to **Discord** and paste the **Webhook URL**.
4. Click **Create**.
5. Click **Send test alert** on the destination.

**Check:** the channel shows a message titled `Test alert from Flarehook`.

For Telegram, ntfy, Pushover, Signal, Slack or email, follow the destination's page in the [sidebar](Home#destinations) instead. The public ntfy.sh server limits messages per IP address, and Cloudflare Workers share their outgoing addresses, so use your own ntfy server or an ntfy.sh account token (see [ntfy](ntfy)).

## 6. Add a routing rule

1. Open **Routing rules** and click **Add rule**.
2. Set **Name** to `Everything to Discord`.
3. Leave **Source** at **Any source** and **Minimum severity** at **Info**.
4. Under **Destinations**, tick **Discord**.
5. Click **Create**.

**Check:** the rule appears on the **Routing rules** page.

## 7. Send a test from Uptime Kuma

1. In Uptime Kuma, open **Settings** → **Notifications** and click **Setup Notification**.
2. Set **Notification Type** to **Webhook**.
3. Set **Post URL** to the webhook URL from step 4.
4. Set **Request Body** to **Preset - application/json**.
5. In **Additional Headers**, enter:

   ```json
   {
     "Authorization": "Bearer <source token>"
   }
   ```

6. Click **Test**, then **Save**.
7. Turn the notification on for your monitors.

**Check:** the Discord channel shows `Uptime Kuma notification`, and the **Alert log** has an entry with the action `sent`.

If nothing arrives, the alert log entry says why. See [Troubleshooting](Troubleshooting).

## Next steps

- Add your other services: [Proxmox VE](Proxmox-VE), [UniFi](UniFi), [Home Assistant](Home-Assistant), [Sonarr, Radarr and other arr apps](Sonarr-Radarr-and-other-arr-apps), or anything else with the [generic adapter](Generic-Adapter).
- Send critical alerts and everything else to different places, and set quiet hours: [Routing rules](Routing-Rules).
- Set **Time zone** under **Settings** in the dashboard, so quiet hours use your local time.
- Learn how repeats and flapping are handled: [Deduplication](Deduplication).
- Put Flarehook on your own domain and add a stricter rate limit: [Limits and hardening](Limits-and-Hardening).
- Back up the database: [Installation: Backups](Installation#backups).
- Keep Flarehook up to date. A button install updates from GitHub's **Actions** tab, or daily on its own: [Updating a button install](Installation#updating-a-button-install).
