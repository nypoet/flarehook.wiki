# Troubleshooting

Start with the response the service got from Flarehook, then check the **Alert log**.

## Reading the alert log

Every alert that passes authentication and parsing is logged. On the **Alert log** page, new entries appear every few seconds.

- Filter by source, severity and result with the selectors at the top.
- Click an entry to see its message, fingerprint and the result for each destination: **delivered** (with "after N attempts" when it took retries), **retrying**, **failed** with the error, or **queued**.
- Quiet hours digests appear as their own entries with the source `digest`.
- **Show raw payload** appears when the source has **Store raw payloads** turned on. Turn it on while setting up a source to see exactly what the service sends.
- **Load older** pages back through older entries.

The same data is available from the [admin API](Admin-API#alert-log), or directly from D1 with Wrangler:

```sh
pnpm exec wrangler d1 execute DB --remote --command \
  "SELECT id, datetime(created_at / 1000, 'unixepoch') AS time, source_slug, status, severity,
          title, action_taken, destinations_notified_json
   FROM alert_logs ORDER BY id DESC LIMIT 20"
```

To follow the Worker's own logs while you send a test webhook, run `pnpm exec wrangler tail`, or open **Workers & Pages** → your Worker → **Observability** in the Cloudflare dashboard.

## The service says the test succeeded, but nothing is in the Alert log

This applies to Uptime Kuma and any other service. Every webhook that reaches Flarehook with a valid token and a readable body is logged, even when no routing rule matches. An empty **Alert log** means the request never got there.

The most common cause is Cloudflare Access. If the `ingest/` application is missing, or its hostname or path is wrong, Access redirects the webhook to its sign-in page. The service follows the redirect, gets `200` from the sign-in page, and reports success.

From version 1.1.1, the **Sources** and **Alert log** pages show **Cloudflare Access is blocking webhooks.** when this happens.

Check with curl, using your address and slug:

```sh
curl -i -X POST https://flarehook.example.workers.dev/ingest/kuma
```

| Response | Meaning |
|---|---|
| `302` with a `Location` on `...cloudflareaccess.com` | Access blocks webhooks. Fix the `ingest/` application ([Authentication](Authentication#2-let-webhooks-through)), or run the [setup command](Authentication#setup-command). |
| `401` with `{"error":"unauthorized"}` | Requests reach Flarehook. Check the service's URL (slug) and its `Authorization` header or token. See [401 unauthorized](#401-unauthorized). |
| `404`, or a web page | The URL is wrong. It must be `https://<your address>/ingest/<slug>`. |

Once Access is set up, only `/ingest/` bypasses it. Every other path, including `/api/health`, redirects to the sign-in page when called from curl or a monitoring tool.

## 401 unauthorized

The response is the same for every cause, so check each:

- **Wrong slug.** The slug in the URL must match the source exactly. Unknown slugs return `401`, not `404`. The **Sources** page shows each source's webhook URL.
- **Disabled source.** A disabled source rejects every request. Its card on the **Sources** page shows a `disabled` badge.
- **Wrong token.** The token is compared exactly. Check for missing characters when copying. If you no longer have the token, use **New token** on the source and update the service.
- **Wrong place.** See [Passing the token](Sending-Webhooks#passing-the-token). With Basic auth the token must be the password, not the username.
- **Another `Authorization` header.** If the request carries `Authorization: Bearer <something>`, that value is used and the `X-Webhook-Token` header and `?token=` parameter are ignored. Remove the other header or put the Flarehook token in it.
- **Cloudflare Access in front of `/ingest`.** If you use [Access](Authentication#cloudflare-access) and webhooks get an Access login page, a redirect or a `403` instead of a Flarehook response, the bypass for `/ingest/*` is missing.

## 400 bad request

| Error | Cause |
|---|---|
| `body must be JSON` | The body is not valid JSON, or a form body (urlencoded or multipart) has no `payload` or `data` field with JSON in it |
| `Expected payload to be a JSON object` | The body is valid JSON but not an object, for example an array or a string |
| `Expected payload to be JSON` | Generic adapter: the body is a plain value, not an object or array |
| Generic mapping messages | The generic adapter's mapping is invalid. See [Validation](Generic-Adapter#validation). |

## 404 not found

The path must be `/ingest/<slug>` and the method must be `POST`. A `GET` or `PUT` to the right path returns `404`.

## 413 payload too large

The body is over 256 KiB. Reduce what the service sends, for example with a smaller custom body.

## 429 too many requests

The [built-in rate limit](Limits-and-Hardening#built-in-rate-limit) allows 120 requests per minute per source and client IP address. A sender that goes over it gets `429` with `Retry-After: 60`. A service that legitimately sends more needs a [higher limit](Limits-and-Hardening#changing-or-turning-it-off). One that suddenly sends far more is usually stuck in a loop.

Requests blocked by a [WAF rate limiting rule](Limits-and-Hardening#waf-rate-limiting-rule) get a Cloudflare error page and never reach Flarehook's logs.

## Accepted but nothing arrived

Check the result in the **Alert log**, or the `action` in the `202` response.

### no route

No routing rule matched. Check on the **Routing rules** page:

- The rule's **Source** is the source that received the alert, or **Any source**.
- The **Minimum severity** is not higher than the alert's severity. Test notifications are usually `info`.
- **Required tags** match the alert's tags exactly, including case. Open the entry in the alert log to compare.
- The rule is enabled.

If there are no rules at all, every alert is logged but none is sent.

### deduplicated

[Deduplication](Deduplication) held the alert back. Common reasons:

- **A repeat within the cooldown.** Wait, or lower **Cooldown (seconds)** on the matching rules. The shortest cooldown among matching rules applies.
- **Test notifications.** The test buttons in Uptime Kuma and the arr apps send alerts with a fixed fingerprint. The second test within the cooldown is deduplicated.
- **A recovery with no known incident.** Recoveries are only delivered when the matching firing alert was. Successful Proxmox backups after successful backups are always deduplicated, and so are recoveries of alerts that quiet hours dropped.
- **Flap damping.** A firing alert shortly after a recovery is held. See [Flap damping](Deduplication#flap-damping).

To see the state for a fingerprint (shown in the alert log entry):

```sh
pnpm exec wrangler d1 execute DB --remote --command \
  "SELECT fingerprint, last_status, last_severity, datetime(last_notified_at / 1000, 'unixepoch'),
          suppressed_count, pending_json IS NOT NULL AS held
   FROM alert_state WHERE fingerprint = 'uptime-kuma:kuma:monitor:7'"
```

### dropped

Either quiet hours with **Drop the notification** applied, or the matching rules have no destinations. Check the rule's quiet hours against the **Time zone** on the **Settings** page: the default is `UTC`, not your local time.

### queued digest

The alert waits for the quiet hours digest, sent within five minutes after the window ends as a log entry with the source `digest`. See [Digests](Routing-Rules#digests).

If no digest arrives after the window ends, check that the destination is still enabled (alerts queued for a disabled destination are discarded) and look for a `digest` entry with the result `failed`.

## Deliveries fail

Delivery happens after the `202` response, so the final result appears in the alert log a moment later:

| Result | Meaning |
|---|---|
| `sent` | Every destination accepted the alert |
| `partial` | Some destinations failed |
| `failed` | Every destination failed |

Open the entry to see the error for each failed destination, for example:

```
failed  Discord  Discord returned 404: {"message": "Unknown Webhook", "code": 10015}
```

To check a destination without waiting for a real alert, use **Send test alert** on the **Destinations** page.

The alert counts as notified for deduplication even if delivery failed, so repeats are held back for the cooldown.

### Retries

Deliveries that may work later are retried by the [scheduled job](Installation#scheduled-jobs):

| Retried | Not retried |
|---|---|
| Network errors and timeouts (no answer within 10 seconds) | `4xx` responses other than `429`, such as `400`, `401`, `403`, `404` |
| `429 Too Many Requests` | Invalid destination settings or a decryption error |
| `5xx` server errors | Email errors |

A delivery is tried at most 5 times. After the first failure, attempts follow about 5, 10, 20 and 40 minutes apart, each up to five minutes later because the job runs every five minutes.

While retries are pending, the alert log shows the destination as **retrying** with the last error. When a retry succeeds, the entry changes to **delivered** "after N attempts", and the result of the entry is recalculated (for example from `failed` to `sent`). When the last attempt fails, the destination is shown as **failed** with the final error.

Retries stop with the error `Destination was removed or disabled` if you delete or disable the destination in the meantime. Retry rows older than 2 days are removed by the daily cleanup.

Common errors:

| Error | Cause |
|---|---|
| `<Service> returned 401` / `403` / `404` | Wrong or revoked webhook URL, token or key |
| `<Service> returned 429` | Rate limited by the service |
| `<Service>: <error>` with no status code | The request failed before a response, for example a DNS error or no answer within 10 seconds |
| `CHANNEL_SECRET_KEY is not set.` | The secret is missing. See [Installation](Installation#channel_secret_key). |
| A decryption error | `CHANNEL_SECRET_KEY` has changed since the destination was saved. The **Destinations** page shows `Stored config cannot be decrypted. Check CHANNEL_SECRET_KEY.` Restore the old key, or edit the destination and enter its settings again. |

### failed with no destinations listed

`failed` with no destinations in the entry means the matching rules only point at destinations that are disabled.

## Telegram

- **`can't parse entities`**: Flarehook escapes all MarkdownV2 characters, so this should not happen. Report it with the alert's title and message.
- **`message is too long`**: Flarehook keeps the whole message within Telegram's 4096-character limit, so this should not happen. Report it with the alert's title, message and tags.
- **`chat not found`**: the chat ID is wrong, or the bot has not been started in that chat or added to the group.
- **Messages land in the wrong topic**: set **Topic ID** on the destination.

## Email is not delivered

| Error | Fix |
|---|---|
| `No sender address: set EMAIL_FROM or the destination's from` | Set the `EMAIL_FROM` [variable](Installation#variables-and-secrets), or **Sender** on the destination |
| `Email binding is not configured` | Restore the `send_email` entry named `EMAIL` in `wrangler.jsonc` |
| `Email: ...` | Cloudflare refused the message. Check that the **Recipient** is a verified destination address and the sender is on the Email Routing domain. See [Email setup](Email#setup). |

If the log says `sent` but nothing arrives, check the recipient's spam folder.

## Dashboard problems

| Symptom | Cause |
|---|---|
| `authentication is not configured correctly` | The settings for the chosen `AUTH_MODE` are missing: `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` for Access, or the OIDC variables and secrets. See [Authentication](Authentication). |
| `unauthorized` in Access mode | The request did not come through Access, or `ACCESS_AUD` does not match the application. Check that the Access application covers the hostname you opened. |
| "Single sign-on is not configured correctly." | OIDC settings are missing, `SESSION_SECRET` is shorter than 32 characters, or the issuer's discovery document cannot be loaded |
| "Could not complete sign-in with the identity provider: `<reason>`." | The code exchange with the provider or the ID token check failed. The reason names the problem; fixes are listed under [Reasons for "Could not complete sign-in"](Authentication#reasons-for-could-not-complete-sign-in). |
| `<email> is not allowed to use this Flarehook instance.` | Add the address to `ALLOWED_EMAILS` or one of the user's groups to `ALLOWED_GROUPS` |
| `cross-origin request rejected` | A write request came from another site. Use the dashboard on the Worker's own hostname. |
| Saving a destination fails with `CHANNEL_SECRET_KEY must be a random value of at least 32 characters. Generate one with: openssl rand -base64 32` | The key is shorter than 32 characters or is `replace-me`. Set a new one from `openssl rand -base64 32` (see [Variables and secrets](Installation#variables-and-secrets)) and save again. Read [CHANNEL_SECRET_KEY](Installation#channel_secret_key) first: changing the key means re-entering existing destinations. |
| Saving a destination fails with `CHANNEL_SECRET_KEY is not set.` | The secret is missing. Set it as described in [CHANNEL_SECRET_KEY](Installation#channel_secret_key). |

More sign-in errors are listed under [Sign-in errors](Authentication#sign-in-errors).

## Deploy to Cloudflare button

If the setup page hangs on "Loading dashboard..." behind the "Select an account to continue" list (seen with several accounts while already signed in), open this address with your account ID instead. The ID is in the dashboard's address bar, or search the dashboard for **Copy account ID**.

```
https://dash.cloudflare.com/<ACCOUNT_ID>/workers-and-pages/create/deploy-to-workers?repository=https://github.com/nypoet/flarehook
```

## Changes do not apply

Other Worker instances cache sources, rules and settings for up to 10 seconds. Wait a few seconds and send the webhook again.

Worker variables and secrets changed in the Cloudflare dashboard apply after you click **Deploy** on the **Variables and Secrets** page.
