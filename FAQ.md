# FAQ

## Does Flarehook need a paid Cloudflare plan?

No. It uses Workers and D1 only, and is designed to stay within the free plan's limits.

## What are the free plan limits, and will I hit them?

The ones that matter are 100,000 Worker requests per day, 10 ms of CPU time per request, 50 outbound requests per invocation, 100,000 D1 rows written per day and 5 GB of D1 storage. A homelab sending a few hundred or a few thousand alerts a day stays far below them. Each accepted alert writes a few rows, and the daily cleanup keeps the database small. [Limits and hardening](Limits-and-Hardening#cloudflare-workers-free-plan) shows how each limit relates to Flarehook.

## Why D1 and not Workers KV?

Deduplication reads an alert's previous state and writes the new one on every webhook, and a recovery that arrives seconds after an alert has to see that alert. KV is eventually consistent, so a read right after a write in another location can return the old value, and the KV free plan allows far fewer writes per day than D1. D1 is a SQL database, which also covers the alert log, its filters and the routing configuration in one place.

## Can I run it without Cloudflare?

No. Flarehook is built for the Workers runtime, D1 and Email Routing.

## Is there a dashboard?

Yes. Open the Worker's URL in a browser. You manage sources, destinations, routing rules and settings there, and watch incoming alerts on the **Alert log** page. Sign-in goes through Cloudflare Access or your own OpenID Connect provider; see [Authentication](Authentication). Everything the dashboard does is also available through the [admin API](Admin-API).

## Are digests sent?

Yes. Alerts queued during quiet hours are sent as one digest message per rule and destination within five minutes after the quiet window ends. See [Digests](Routing-Rules#digests).

## Are failed deliveries retried?

Yes, when the failure may be temporary: timeouts, network errors, `429` and `5xx` responses. A delivery is tried up to five times in total over about 75 minutes. See [Retries](Troubleshooting#retries).

## Can my homelab services reach Flarehook without opening ports?

Yes. Your services make outgoing HTTPS requests to the Worker. Nothing in your network needs to accept incoming connections.

## How do I back up the database?

Export it with Wrangler:

```sh
pnpm exec wrangler d1 export flarehook --remote --output flarehook-backup.sql
```

Replace `flarehook` with your database name if you changed it. The file is plain SQL. D1 also keeps a point-in-time history (Time Travel) that you can restore from within its retention period.

Destination settings in the export are encrypted, so keep a copy of `CHANNEL_SECRET_KEY` with your backups. Without the same key, a restored database has sources, rules and history, but every destination has to be set up again.

## What happens if I change CHANNEL_SECRET_KEY?

There is no re-encryption step. After the key changes, Flarehook cannot decrypt any stored destination:

- The **Destinations** page shows `Stored config cannot be decrypted. Check CHANNEL_SECRET_KEY.` for each one.
- Deliveries to those destinations fail.
- Sources, routing rules, settings and the alert log are not affected.

To finish the change, edit each destination and enter its settings again; they are then saved with the new key. If you changed the key by mistake, setting the old value back makes the destinations you have not re-entered work again. See [CHANNEL_SECRET_KEY](Installation#channel_secret_key).

## Can I use my own domain?

Yes. Add a custom domain to the Worker in the Cloudflare dashboard. The domain has to be a zone in the same Cloudflare account. Then:

- With Cloudflare Access, add the new hostname to the Access application.
- With OIDC, register `https://<your domain>/auth/callback` as a redirect URI at your identity provider. Flarehook builds the redirect URI from the hostname you sign in on.
- Point your services' webhooks at the new hostname. The ingest path and tokens stay the same.

The `workers.dev` address keeps working unless you turn it off. A custom domain also lets you add a [WAF rate limiting rule](Limits-and-Hardening#waf-rate-limiting-rule).

## Can I run more than one Flarehook?

Yes, as separate Workers, each with its own database. In the same Cloudflare account, give the second one a different Worker `name` in `wrangler.jsonc` and a different database name, either with `database_name` in `wrangler.jsonc` or with the `D1_DATABASE_NAME` environment variable when you run `pnpm run deploy`. Also give its `ratelimits` entry a different `namespace_id`, or the two instances share rate limit counters. Each instance has its own sources, destinations, rules, settings and `CHANNEL_SECRET_KEY`. See [The D1 database](Installation#the-d1-database).

Most homelabs do not need this: one instance handles many sources, and routing rules can send each source to different destinations.

## What data does Flarehook store?

Everything is in your D1 database, in your Cloudflare account:

| Table | Contents |
|---|---|
| `sources` | Name, slug, adapter type, adapter settings and the SHA-256 hash of the token |
| `destinations` | Name, type and the settings encrypted with `CHANNEL_SECRET_KEY` |
| `routing_rules` | Rule settings |
| `settings` | Time zone and log retention |
| `alert_state` | Per fingerprint: last status, severity, time of the last notification and an alert held by [flap damping](Deduplication), if any |
| `alert_logs` | One entry per received alert: source, status, severity, title, message, action taken, the destinations notified and, if **Store raw payloads** is on for the source, the raw payload |
| `digest_queue` | Alerts queued during quiet hours until the digest is sent |
| `delivery_retries` | Failed deliveries waiting for a retry |

Flarehook does not store the IP addresses of webhook senders or dashboard users. The [daily cleanup](Installation#scheduled-jobs) removes old log entries, state, digest rows and retries.

## Can I add two instances of the same service?

Yes. Create one source per instance, each with its own slug and token. Use the **Source** field in [routing rules](Routing-Rules) to treat them differently.

## How are tokens and credentials stored?

Source tokens are stored only as SHA-256 hashes, so they cannot be read back. Destination secrets such as webhook URLs and bot tokens are never shown again in the dashboard after saving. Destination settings are encrypted with AES-GCM using a key derived from `CHANNEL_SECRET_KEY`. See [Installation](Installation#channel_secret_key).

## Are webhook payloads stored?

Only when **Store raw payloads** is turned on for the source. Otherwise only the parsed alert (title, message, status, severity, fingerprint) is logged.

## My service is not supported. What now?

Try the [generic adapter](Generic-Adapter) first. If it does not cover your service, open an adapter request on GitHub with sample payloads, ideally an alert and its recovery, with hostnames and tokens removed.

## I lost a source token. Can I see it again?

No. The token is shown once, when the source is created. Use **New token** on the source's card to get a new one, then update the service. The old token stops working at once.

## Why did I get a recovery for an alert I never saw?

The alert was probably queued for a digest during quiet hours, and the recovery arrived after the quiet window ended. Queued alerts count as notified, so the recovery is delivered right away, while the firing alert waits in the digest until the next scheduled run. Alerts that quiet hours drop do not count, and their recoveries are not sent. See [Quiet hours and deduplication](Routing-Rules#quiet-hours-and-deduplication).

## Why do I not get a message for successful backups?

A successful Proxmox backup is a recovery. Recoveries are only delivered after a delivered failure of the same job. See [Proxmox VE](Proxmox-VE#severity-and-status).
