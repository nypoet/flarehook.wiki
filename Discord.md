# Discord

Posts each alert to a Discord channel as one embed with a colored side bar, through a channel webhook.

## Setup

1. In Discord, open the channel's settings (the gear icon next to the channel name).
2. Go to **Integrations** → **Webhooks** and create a new webhook. Rename it or set an avatar if you like.
3. Click **Copy Webhook URL**.
4. In Flarehook, open **Destinations** and click **Add destination**.
5. Enter a **Name**, set **Type** to **Discord** and paste the **Webhook URL**.
6. Click **Create**, then **Send test alert** on the destination.

You need the **Manage Webhooks** permission on the channel. Anyone with the URL can post to the channel, so treat it as a secret.

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **Webhook URL** | `webhookUrl` | yes | Channel webhook URL, `http` or `https`. Secret. |
| **Display name** | `username` | no | Message author name. Default `Flarehook`. |

Secret fields are not shown again after saving. Leave them unchanged when editing to keep the stored value.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "webhookUrl": "https://discord.com/api/webhooks/<id>/<token>",
  "username": "Homelab"
}
```

## Message format

| Embed part | Content |
|---|---|
| Title | Alert title, linked to the alert URL if there is one |
| Description | Alert message, then the suppressed repeat count if any |
| Color | By status and severity, see [Colors](Alert-Format#colors) |
| Fields | `Status` ([status label](Alert-Format#status-labels)), `Source` (`<source slug> (<adapter>)`), then one field per tag |
| Timestamp | Alert timestamp |

Mentions are turned off (`allowed_mentions` is empty), so `@everyone` in an alert pings nobody.

## Limits

| Item | Limit |
|---|---|
| Title | 256 characters |
| Description | 4096 characters |
| Tag fields | First 20 tags |
| Tag name / value | 256 / 1024 characters |

Longer text is cut and ends with `…`.

A `429` from Discord's webhook rate limit or a Discord server error is [retried](Troubleshooting#retries). Other errors, such as `404` for a deleted webhook, are not.
