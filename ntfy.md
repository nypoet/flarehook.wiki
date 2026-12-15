# ntfy

The `ntfy` destination publishes to a topic on ntfy.sh or on your own ntfy server.

## Configuration

On the **Destinations** page of the dashboard, click **Add destination**, enter a **Name**, choose the type **ntfy**, fill in the fields below and click **Create**.

| Dashboard field | API field | Required | Meaning |
|---|---|---|---|
| **Topic** | `topic` | yes | Topic name. 1 to 64 characters: letters, digits, `_` and `-`. |
| **Server URL** | `serverUrl` | no | Server base URL. Defaults to `https://ntfy.sh`. A trailing `/` is removed. |
| **Access token** | `token` | no | Access token, sent as `Authorization: Bearer <token>` |

The JSON below is the `config` object used by the [admin API](Admin-API#destinations).

```json
{
  "serverUrl": "https://ntfy.example.com",
  "topic": "homelab-alerts",
  "token": "<ntfy access token>"
}
```

After saving, **Access token** is never shown again. When you edit the destination, leave the field as it is to keep the stored value, or type a new one.

Use **Send test alert** on the destination's card to check the settings. It sends an info alert titled `Test alert from Flarehook` and shows the error if delivery fails.

## Getting the values

- **Topic**: any name you choose. Subscribe to the same topic in the ntfy app. On ntfy.sh, topics are public to anyone who knows the name, so pick a name that is hard to guess or use an account with access control.
- **Token**: create an access token in the ntfy web app under your account settings, or with `ntfy token add <user>` on a self-hosted server. Only token auth is supported; username and password are not.
- **Server URL**: the public URL of your ntfy server. Flarehook runs on Cloudflare, so a server that is only reachable inside your LAN will not work.

## Message format

Flarehook uses ntfy's JSON publishing API (a `POST` to the server root with the topic in the body).

| ntfy field | Content |
|---|---|
| `title` | `[<status label>] <alert title>`, for example `[Critical] Jellyfin is down` |
| `message` | Alert message, suppressed repeat count, tags as `name: value`, source, and URL |
| `click` | Alert URL, when there is one |
| `priority` | See below |
| `tags` | One emoji shortcode, see below |

### Priority and tags

| Alert | Priority | Tag |
|---|---|---|
| Resolved | 3 (default) | `white_check_mark` |
| Critical | 5 (max) | `rotating_light` |
| Warning | 4 (high) | `warning` |
| Info | 3 (default) | `information_source` |

Resolved alerts always use priority 3, whatever the severity of the incident. The ntfy apps show the tag as an emoji in front of the title.

## Limits

- **The public ntfy.sh server and shared IP addresses.** ntfy.sh limits anonymous publishing per sending IP address. Cloudflare Workers send requests from addresses shared with many other Workers, so anonymous messages to ntfy.sh often fail with `429 limit reached: daily message quota reached`. Create an account on ntfy.sh, generate an access token and put it in **Access token**, so messages count against your account instead. A self-hosted ntfy server that is reachable from the internet avoids the problem entirely.
- Flarehook does not shorten the message. Server-side message size limits apply.
- A failed publish is logged with ntfy's response, for example `ntfy returned 401` or `ntfy returned 403` when the token is missing or wrong, or does not have write access to the topic.
