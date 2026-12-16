# Email

Sends email through Cloudflare Email Routing, using the Worker's `EMAIL` binding. No outside mail provider is needed.

## Setup

1. In the Cloudflare dashboard, enable Email Routing on one of your domains.
2. Go to **Compute** → **Email Service** → **Email Routing** → **Destination Addresses**, add each recipient, and click the link in the verification email.
3. Pick a sender address on that domain, for example `alerts@example.com`. Set it as the `EMAIL_FROM` [variable](Installation#variables-and-secrets), or as **Sender** on each destination.
4. In Flarehook, open **Destinations** and click **Add destination**.
5. Enter a **Name**, set **Type** to **Email**, and fill in **Recipient**.
6. Click **Create**, then **Send test alert** on the destination.

Workers can only send to verified destination addresses, unless the account and sender domain are set up for Cloudflare Email Sending, which can lift that restriction.

The binding is declared in `wrangler.jsonc`:

```jsonc
"send_email": [{ "name": "EMAIL" }],
```

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **Recipient** | `to` | yes | A verified Email Routing destination address |
| **Sender** | `from` | no | Overrides `EMAIL_FROM`. Must be on the Email Routing domain. |

Both must be plain addresses (`name@domain.tld`). Display names such as `Flarehook <alerts@example.com>` are rejected; the sender name is always `Flarehook`.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "to": "you@example.com",
  "from": "alerts@example.com"
}
```

## Message format

| Part | Content |
|---|---|
| From | `Flarehook <from address>` |
| Subject | `[<status label>] <alert title>` ([status labels](Alert-Format#status-labels)), for example `[Critical] Jellyfin is down` |
| Text body | Alert message, suppressed repeat count, tags as `name: value`, source, and URL |
| HTML body | The same content, with the subject as a heading and a left border in the [alert color](Alert-Format#colors). All alert text is HTML-escaped. |

## Errors

| Error in the alert log | Cause |
|---|---|
| `Email binding is not configured` | The `send_email` binding named `EMAIL` is missing from `wrangler.jsonc` |
| `No sender address: set EMAIL_FROM or the destination's from` | Neither `EMAIL_FROM` nor `from` is set |
| `Email: <message from Cloudflare>` | Cloudflare refused the message, typically because the recipient is not a verified destination address or the sender is not on an Email Routing domain |

See [Troubleshooting](Troubleshooting#email-is-not-delivered).
