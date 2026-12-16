# Signal

Sends each alert as a Signal message through your own [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api) server, to phone numbers or Signal groups.

The Signal destination is new in version 1.2.0. It is tested against the signal-cli-rest-api interface but has not yet been run against a live server; report problems in the [issue tracker](https://github.com/nypoet/flarehook/issues).

## Setup

Run signal-cli-rest-api:

1. Start the container. The project's README uses:

   ```sh
   mkdir -p $HOME/.local/share/signal-api
   sudo docker run -d --name signal-api --restart=always -p 8080:8080 \
     -v $HOME/.local/share/signal-api:/home/.local/share/signal-cli \
     -e 'MODE=native' bbernhard/signal-cli-rest-api
   ```

   `MODE` can also be `normal`, `json-rpc` or `json-rpc-native`. See the README for the differences.

2. Link it to your Signal account as a secondary device: open `http://localhost:8080/v1/qrcodelink?device_name=signal-api` in a browser, then in Signal on your phone go to **Settings** → **Linked devices** and scan the QR code. To register a separate number instead, follow the project's documentation.
3. Make the server reachable from the internet, for example with a Cloudflare Tunnel to `http://localhost:8080`. Flarehook runs on Cloudflare and cannot reach your LAN.
4. Protect it. Anyone who can reach the API can send messages from your number. Either put basic auth in front of it, or protect the tunnel hostname with Cloudflare Access and a service token:
   1. Go to **Zero Trust** → **Access controls** → **Service credentials** → **Service Tokens** and click **Create Service Token**.
   2. Name it, choose a duration, and click **Generate token**. Copy the **Client ID** and **Client Secret**. The secret is shown only once.
   3. Create an Access application for the signal-cli-rest-api hostname with a policy whose action is **Service Auth** and that includes the service token.

Find group IDs, if you want to send to a group: `GET /v1/groups/<sender number>` on the server lists the groups; use the `id` field, which starts with `group.`.

Add the destination:

1. In Flarehook, open **Destinations** and click **Add destination**.
2. Enter a **Name**, set **Type** to **Signal**, and fill in the [settings](#settings).
3. Click **Create**, then **Send test alert** on the destination.

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **signal-cli-rest-api URL** | `serverUrl` | yes | Server base URL, `http` or `https`. Trailing `/` removed. Must be reachable from the internet. |
| **Sender number** | `number` | yes | The number registered or linked in signal-cli-rest-api, in international format such as `+15551234567`. Spaces, brackets and `-` are removed. |
| **Recipients** | `recipients` | yes | Phone numbers in international format, or group IDs (`group.…`), separated by commas. Duplicates are removed. |
| **Username** | `username` | no | For a server behind basic auth |
| **Password** | `password` | no | For basic auth. Secret. |
| **Access service token client ID** | `accessClientId` | no | For a server behind Cloudflare Access. Set together with the secret. |
| **Access service token client secret** | `accessClientSecret` | no | Sent with the client ID. Secret. |

Secret fields are not shown again after saving. Leave them unchanged when editing to keep the stored value.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "serverUrl": "https://signal.example.com",
  "number": "+15551234567",
  "recipients": ["+15557654321", "group.abc123="],
  "username": "flarehook",
  "password": "<password>",
  "accessClientId": "<client id>.access",
  "accessClientSecret": "<client secret>"
}
```

In the API, `recipients` can also be one string separated by commas, spaces or semicolons.

## Message format

Flarehook posts to `<serverUrl>/v2/send` with all recipients in one request. The message is plain text:

```
[Critical] Jellyfin is down

connect ECONNREFUSED 192.168.1.20:8096

4 repeat notifications suppressed since the last message.

monitor: Jellyfin
target: http://192.168.1.20:8096

Source: kuma (uptime-kuma)
http://192.168.1.20:8096
```

The first line is the [status label](Alert-Format#status-labels) and title. Then come the message, the suppressed repeat count, tags, the source and the URL, each only when present.

Basic auth is sent as an `Authorization: Basic` header. The Access service token is sent as `CF-Access-Client-Id` and `CF-Access-Client-Secret` headers.

## Errors

| Error | Meaning |
|---|---|
| `Signal returned 4xx` (other than `429`) | Wrong number, recipient, credentials or Access policy. Not retried. |
| `Signal returned 429`, `5xx`, or a timeout or network error | [Retried](Troubleshooting#retries) |
| `Signal redirected the request to …` | A login page answered instead of the server, usually Cloudflare Access rejecting the service token. Check the client ID and secret and the Access policy. Not retried. |
| `"<value>" is not a phone number in international format (+15551234567) or a group ID (group.…)` | A recipient is invalid. Shown when saving. |
| `number must be the registered Signal number in international format, like +15551234567` | **Sender number** is invalid |
| `accessClientId and accessClientSecret must be set together` | Only one of the two service token fields is filled in |
