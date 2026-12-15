# Discord

The `discord` destination posts to a channel through a Discord webhook. Each alert becomes one embed with a colored side bar.

## Configuration

On the **Destinations** page of the dashboard, click **Add destination**, enter a **Name**, choose the type **Discord**, fill in the fields below and click **Create**.

| Dashboard field | API field | Required | Meaning |
|---|---|---|---|
| **Webhook URL** | `webhookUrl` | yes | The channel webhook URL. Must be `http` or `https`. |
| **Display name** | `username` | no | Name shown as the message author. Defaults to `Flarehook`. |

The JSON below is the `config` object used by the [admin API](Admin-API#destinations).

```json
{
  "webhookUrl": "https://discord.com/api/webhooks/<id>/<token>",
  "username": "Homelab"
}
```

After saving, **Webhook URL** is never shown again. When you edit the destination, leave the field as it is to keep the stored value, or type a new one.

Use **Send test alert** on the destination's card to check the settings. It sends an info alert titled `Test alert from Flarehook` and shows the error if delivery fails.

## Getting the webhook URL

1. Open the channel's settings (the gear icon next to the channel name).
2. Go to **Integrations > Webhooks** and create a new webhook.
3. Optionally rename it and set an avatar.
4. Click **Copy Webhook URL**.

You need the **Manage Webhooks** permission on the channel. Anyone with the URL can post to the channel, so treat it as a secret.

## Message format

| Embed part | Content |
|---|---|
| Title | Alert title, linked to the alert URL when there is one |
| Description | Alert message, followed by the suppressed repeat count when there is one |
| Color | See below |
| Fields | `Status`, `Source` (`<source slug> (<adapter>)`), then one field per tag |
| Timestamp | Alert timestamp |

Mentions are disabled (`allowed_mentions` is empty), so text such as `@everyone` in an alert does not ping anyone.

### Colors

| Alert | Color |
|---|---|
| Resolved | `#30a46c` (green) |
| Critical | `#e5484d` (red) |
| Warning | `#f5a524` (orange) |
| Info | `#3b82f6` (blue) |

Resolved alerts are always green. Other alerts use the color of their severity.

### Status field

| Alert | Status field |
|---|---|
| `resolved` | `Resolved` |
| `firing`, severity `critical` | `Critical` |
| `firing`, other severity | `Warning` |
| `info` | `Info` |

## Limits

| Item | Limit |
|---|---|
| Title | 256 characters |
| Description | 4096 characters |
| Tag fields | first 20 tags |
| Tag name / value | 256 / 1024 characters |

Longer text is cut and ends with `…`.

Discord rate limits webhooks. A rate-limited or failed request is recorded as a failed delivery in the alert log (for example `Discord returned 429`). Failed deliveries are not retried in the current release. See [Troubleshooting](Troubleshooting#deliveries-fail).
