# Limits and hardening

This page lists the limits Flarehook enforces, the Cloudflare plan limits it is designed around, and how to protect the ingest endpoint against floods.

## Flarehook's own limits

| Limit | Value | What happens |
|---|---|---|
| Ingest body size | 256 KiB | `413 payload too large` |
| Ingest rate | 120 requests per 60 seconds per source and client IP, in each Cloudflare location | `429 Too Many Requests` with `Retry-After: 60`. See [Built-in rate limit](#built-in-rate-limit). |
| Alert title / message | 256 / 4000 characters | Cut and ended with `…` |
| Raw payload in the alert log | 32,768 characters | Cut |
| Outbound requests per scheduled run | 30 | Remaining work waits for the next run, five minutes later |
| Held flap alerts released per scheduled run | 10 | The rest are released in later runs |
| Alerts read into one digest | 200 | The rest go into the next digest |
| Alerts listed in one digest message | 30 | The rest are counted as "…and N more." |
| Delivery attempts | 5 in total | See [Retries](Troubleshooting#retries) |

## Cloudflare Workers Free plan

Flarehook is built to run on the Workers Free plan. The limits that matter are:

| Limit | Free plan | How Flarehook stays within it |
|---|---|---|
| CPU time per invocation | 10 ms | An ingest request normally does one SHA-256 hash, one JSON parse and a few D1 queries. Delivery to destinations runs after the response in `waitUntil`, where waiting for the network does not count as CPU time. |
| Requests per day | 100,000 | Every webhook, dashboard request and scheduled run counts. |
| Subrequests per invocation | 50 | Scheduled runs make at most 30 outbound requests. One ingest request makes one request per destination. |
| D1 rows written per day | 100,000 | Each accepted alert writes a few rows (state, log entry, digest queue). |
| D1 storage | 5 GB | Old logs and state are removed by the [daily cleanup](Installation#scheduled-jobs). |

Plan limits change from time to time. Check Cloudflare's current Workers and D1 pricing pages if you are close to any of them.

### Checking CPU time

`wrangler.jsonc` enables Workers observability, so each request and scheduled run is logged. Open **Workers & Pages → flarehook → Logs** in the Cloudflare dashboard. Each event shows `cpuTimeMs` and `wallTimeMs`. `wallTimeMs` includes time spent waiting for D1 and for destinations, so it is normally much higher than `cpuTimeMs`.

If ingest requests come close to 10 ms of CPU, look at the payloads: very large bodies take longer to parse.

## Built-in rate limit

`wrangler.jsonc` declares a rate limiting binding:

```jsonc
"ratelimits": [
  {
    "name": "INGEST_LIMITER",
    "namespace_id": "4170",
    "simple": { "limit": 120, "period": 60 }
  }
]
```

Each ingest request is counted under a key made of the source slug and the client IP address (from the `cf-connecting-ip` header). The check runs before the token is checked, so a flood of requests with wrong tokens is turned away early. Because the client IP is part of the key, someone flooding a source from one address does not block a real sender on another address.

Over the limit, Flarehook answers:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60

{"error":"rate limit exceeded"}
```

Whether the sender tries again later depends on the service, so keep the limit well above what your services send in normal operation.

### What the limit does and does not do

Cloudflare's [rate limiting binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/) is approximate by design:

- Limits are counted separately in each Cloudflare location. A sender whose requests reach several locations gets the limit in each of them.
- Counts are eventually consistent, so short bursts can go past the limit before requests are rejected.

Treat it as a guard against a runaway sender, such as a misconfigured automation posting in a loop, not as a security boundary. Source tokens are what keep other people from sending alerts.

### Changing or turning it off

- To change the limit, edit `limit` in the block. `period` can be `10` or `60` seconds.
- To turn it off, remove the `ratelimits` block. Flarehook skips the check when the binding is missing.
- `namespace_id` must be unique among the rate limiters in your Cloudflare account. Bindings with the same `namespace_id` share their counters, so if another Worker in your account already uses `4170`, pick a different number.

Deploy again after changing the block.

## WAF rate limiting rule

For a stricter limit that applies before the Worker runs, add a WAF rate limiting rule. WAF rules belong to a zone, so this only works when Flarehook is served on a **custom domain** in one of your zones. They do not apply to `*.workers.dev` hostnames. If flood protection matters to you, serve Flarehook on a custom domain.

In the Cloudflare dashboard, open the zone of the custom domain and go to **Security → WAF → Rate limiting rules**. Create a rule with:

| Setting | Value |
|---|---|
| Expression | `(http.request.uri.path wildcard r"/ingest/*")`, or the equivalent `starts_with(http.request.uri.path, "/ingest/")` |
| Characteristics | IP |
| Rate | for example 60 requests per 10 seconds |
| Action | Block, for 10 seconds |

The Free plan includes one rate limiting rule with a 10-second period. Check your plan's rate limiting allowance for longer periods or more rules.

Unlike the built-in limit, a WAF rule stops requests before they reach the Worker, so blocked requests do not count against your Workers request allowance.

## Other hardening

- **Use a token header.** Prefer `Authorization: Bearer` or `X-Webhook-Token` over the `?token=` query parameter where the service allows it. See [Sending webhooks](Sending-Webhooks#passing-the-token).
- **One source per service.** Separate tokens let you rotate one with **New token** without touching the others.
- **Turn off raw payload storage** once a source works. **Store raw payloads** keeps full webhook bodies, which may contain hostnames and other details.
- **Restrict sign-in.** With OpenID Connect, use `ALLOWED_EMAILS` or `ALLOWED_GROUPS` rather than `OIDC_ALLOW_ANY_USER`. See [Authentication](Authentication).
- **Keep `CHANNEL_SECRET_KEY` safe.** It protects every stored destination credential. See [Installation](Installation#channel_secret_key).
