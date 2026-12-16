# Slack

Posts each alert to a Slack channel through an incoming webhook, as an attachment with a colored bar and Block Kit blocks.

## Setup

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App**. Create it in your workspace.
2. In the app's settings, open **Incoming Webhooks** and turn on **Activate Incoming Webhooks**.
3. Click **Add New Webhook to Workspace**, pick the channel, and click **Authorize**.
4. Copy the new URL from **Webhook URLs for Your Workspace**.
5. In Flarehook, open **Destinations** and click **Add destination**.
6. Enter a **Name**, set **Type** to **Slack** and paste the **Incoming webhook URL**.
7. Click **Create**, then **Send test alert** on the destination.

Each webhook posts to one channel. For another channel, create another webhook and destination.

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **Incoming webhook URL** | `webhookUrl` | yes | Incoming webhook URL, `http` or `https`. Secret. |

Secret fields are not shown again after saving. Leave them unchanged when editing to keep the stored value.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "webhookUrl": "https://hooks.slack.com/services/<workspace>/<channel>/<secret>"
}
```

## Message format

- A section with the [status label](Alert-Format#status-labels) in bold and the title, linked to the alert URL if there is one, followed by the message.
- A section with up to 10 tags as fields.
- A context line with the source (`<source slug> (<adapter>)`) and the suppressed repeat count, if any.
- The bar uses the [alert colors](Alert-Format#colors).
- The plain `text`, used for notifications and previews, is `[<status label>] <title>`.

`&`, `<` and `>` in alert text are escaped, so alert text cannot create links or mentions such as `<!channel>`.

## Limits

- The main section is cut to 3000 characters, each tag field to 2000.
- Only the first 10 tags are shown.
