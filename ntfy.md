# ntfy

Publishes each alert to a topic on ntfy.sh or your own ntfy server.

## Setup

1. Pick a topic name: 1 to 64 letters, digits, `_` or `-`. On ntfy.sh, topics are public to anyone who knows the name, so make it hard to guess or use access control.
2. Create an access token: in the ntfy web app under your account settings, or with `ntfy token add <user>` on your own server. On ntfy.sh a token is close to required, see [Limits](#limits).
3. Subscribe to the topic in the ntfy app on your phone.
4. In Flarehook, open **Destinations** and click **Add destination**.
5. Enter a **Name**, set **Type** to **ntfy**, and fill in **Topic**, **Access token** and, for your own server, **Server URL**.
6. Click **Create**, then **Send test alert** on the destination.

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **Topic** | `topic` | yes | 1 to 64 characters: letters, digits, `_` and `-` |
| **Server URL** | `serverUrl` | no | Default `https://ntfy.sh`. A trailing `/` is removed. Must be reachable from the internet. |
| **Access token** | `token` | no | Sent as `Authorization: Bearer <token>`. Username and password are not supported. Secret. |

Secret fields are not shown again after saving. Leave them unchanged when editing to keep the stored value.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "serverUrl": "https://ntfy.example.com",
  "topic": "homelab-alerts",
  "token": "<ntfy access token>"
}
```

## Message format

Flarehook uses ntfy's JSON publishing API (a `POST` to the server root with the topic in the body).

| ntfy field | Content |
|---|---|
| `title` | `[<status label>] <alert title>` ([status labels](Alert-Format#status-labels)), for example `[Critical] Jellyfin is down` |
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

- **ntfy.sh without a token.** ntfy.sh limits anonymous publishing per IP address, and Workers send from addresses shared with many other Workers. Anonymous messages to ntfy.sh often fail with `429 limit reached: daily message quota reached`. Use an ntfy.sh account with an **Access token**, or your own server.
- Flarehook does not shorten the message. Server-side message size limits apply.
- `ntfy returned 401` or `403`: the token is missing, wrong, or has no write access to the topic.
