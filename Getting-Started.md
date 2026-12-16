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

**Check:** `https://flarehook.example.workers.dev/api/health` shows `{"status":"ok"}`.

## 3. Secure the dashboard with Cloudflare Access

To use your own identity provider instead, follow [Authentication: OpenID Connect](Authentication#openid-connect) and skip to step 4.

Protect the dashboard:

1. In the Cloudflare dashboard, go to **Zero Trust** → **Access controls** → **Applications**.
2. Click **Create new application**, choose **Self-hosted and private**, then **Add public hostname**. Enter your Flarehook hostname and leave **Path** empty.
3. Add a policy with the action **Allow** and an **Include** rule **Emails** set to your email address.
4. Save the application.

Let webhooks through:

1. Create a second **Self-hosted and private** application with the same hostname and **Path** `ingest/`.
2. Add a policy with the action **Bypass** and an **Include** rule **Everyone**.
3. Save the application.

Connect Flarehook to Access:

1. Open the first application again and navigate to **Additional settings** → **AUD tag**. Copy the **Application Audience (AUD) Tag**. Do not copy the tag shown in the Worker's own settings; it can belong to a different application.
2. Find your team domain under **Zero Trust** → **Settings**, for example `myteam.cloudflareaccess.com`.
3. Go to **Workers & Pages** → your Worker → **Settings** → **Variables and Secrets**.
4. Add two variables of type **Text**:

   | Name | Value |
   |---|---|
   | `ACCESS_TEAM_DOMAIN` | your team domain |
   | `ACCESS_AUD` | the AUD tag |

5. Click **Deploy** to apply them.

**Check:** opening `https://flarehook.example.workers.dev` asks you to sign in, then shows the **Alert log**. And this command returns `{"error":"unauthorized"}`, not a Cloudflare login page:

```sh
curl -X POST https://flarehook.example.workers.dev/ingest/test
```

If sign-in fails, see [Authentication: Checking the setup](Authentication#checking-the-setup).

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

For Telegram, ntfy, Pushover, Slack or email, follow the destination's page in the [sidebar](Home#destinations) instead. The public ntfy.sh server limits messages per IP address, and Cloudflare Workers share their outgoing addresses, so use your own ntfy server or an ntfy.sh account token (see [ntfy](ntfy)).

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
