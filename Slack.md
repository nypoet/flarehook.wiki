# Slack

The `slack` destination posts to a Slack channel through an incoming webhook.

## Configuration

On the **Destinations** page of the dashboard, click **Add destination**, enter a **Name**, choose the type **Slack**, fill in the fields below and click **Create**.

| Dashboard field | API field | Required | Meaning |
|---|---|---|---|
| **Incoming webhook URL** | `webhookUrl` | yes | Incoming webhook URL. Must be `http` or `https`. |

The JSON below is the `config` object used by the [admin API](Admin-API#destinations).

```json
{
  "webhookUrl": "https://hooks.slack.com/services/<workspace>/<channel>/<secret>"
}
```

After saving, **Incoming webhook URL** is never shown again. When you edit the destination, leave the field as it is to keep the stored value, or type a new one.

Use **Send test alert** on the destination's card to check the settings. It sends an info alert titled `Test alert from Flarehook` and shows the error if delivery fails.

## Getting the webhook URL

1. Go to api.slack.com/apps and create a new app **From scratch** in your workspace.
2. Under **Features**, open **Incoming Webhooks** and turn them on.
3. Add a new webhook, pick the channel, and allow access.
4. Copy the webhook URL.

Each webhook posts to the channel chosen when it was created. To post to another channel, create another webhook and another destination.

## Message format

Each alert is sent as an attachment with a colored bar and Block Kit blocks:

- A section with the status label in bold and the title, linked to the alert URL when there is one, followed by the message.
- A section with up to 10 tags as fields.
- A context line with the source (`<source slug> (<adapter>)`) and the suppressed repeat count, when there is one.

The plain `text` of the message, used for notifications and previews, is `[<status label>] <title>`.

### Colors

| Alert | Color |
|---|---|
| Resolved | `#30a46c` (green) |
| Critical | `#e5484d` (red) |
| Warning | `#f5a524` (orange) |
| Info | `#3b82f6` (blue) |

### Status label

| Alert | Label |
|---|---|
| `resolved` | `Resolved` |
| `firing`, severity `critical` | `Critical` |
| `firing`, other severity | `Warning` |
| `info` | `Info` |

### Escaping

`&`, `<` and `>` in alert text are escaped, so alert text cannot create links or mentions such as `<!channel>`.

## Limits

- The main section is cut to 3000 characters, each tag field to 2000.
- Only the first 10 tags are shown.
