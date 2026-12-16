# FAQ

## Does Flarehook need a paid Cloudflare plan?

No. It uses Workers and D1 only, and is designed to stay within the free plan's limits.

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
