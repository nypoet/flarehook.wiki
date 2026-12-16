# Email

The `email` destination sends email through Cloudflare Email Routing, using the Worker's `EMAIL` binding. No outside mail provider is needed.

## Requirements

1. Enable Email Routing on a domain in your Cloudflare account.
2. Add and verify each recipient: go to **Compute** → **Email Service** → **Email Routing** → **Destination Addresses**, add the address, and click the link in the verification email.
3. Choose a sender address on that domain, for example `alerts@example.com`, and set it as the `EMAIL_FROM` [variable](Installation#variables-and-secrets), or as **Sender** on each destination.

Workers can only send to verified destination addresses unless the account and sender domain are set up for Cloudflare Email Sending, which can lift that restriction.

The Worker sends through the `send_email` binding named `EMAIL` in `wrangler.jsonc`:

```jsonc
"send_email": [{ "name": "EMAIL" }],
```

## Configuration

On the **Destinations** page of the dashboard, click **Add destination**, enter a **Name**, choose the type **Email**, fill in the fields below and click **Create**.

| Dashboard field | API field | Required | Meaning |
|---|---|---|---|
| **Recipient** | `to` | yes | Recipient address. Must be a verified Email Routing destination address. |
| **Sender** | `from` | no | Sender address. Overrides `EMAIL_FROM`. Must be on a domain with Email Routing. |

The JSON below is the `config` object used by the [admin API](Admin-API#destinations).

```json
{
  "to": "you@example.com",
  "from": "alerts@example.com"
}
```

Both fields must look like an email address (`name@domain.tld`). Display names such as `Flarehook <alerts@example.com>` are not accepted; the sender name is always `Flarehook`.

Use **Send test alert** on the destination's card to check the settings. It sends an info alert titled `Test alert from Flarehook` and shows the error if delivery fails.

## Message format

| Part | Content |
|---|---|
| From | `Flarehook <from address>` |
| Subject | `[<status label>] <alert title>`, for example `[Critical] Jellyfin is down` |
| Text body | Alert message, suppressed repeat count, tags as `name: value`, source, and URL |
| HTML body | The same content, with the subject as a heading and a colored left border |

The border uses the same colors as the other destinations: green (`#30a46c`) for resolved, red (`#e5484d`) for critical, orange (`#f5a524`) for warning and blue (`#3b82f6`) for info. All alert text is HTML-escaped.

The status label is `Resolved`, `Critical` (firing and critical), `Warning` (other firing alerts) or `Info`.

## Errors

| Error in the alert log | Cause |
|---|---|
| `Email binding is not configured` | The `send_email` binding named `EMAIL` is missing from `wrangler.jsonc` |
| `No sender address: set EMAIL_FROM or the destination's from` | Neither `EMAIL_FROM` nor `from` is set |
| `Email: <message from Cloudflare>` | Cloudflare refused the message, typically because the recipient is not a verified destination address or the sender is not on an Email Routing domain |

See [Troubleshooting](Troubleshooting#email-is-not-delivered).
