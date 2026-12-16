# Sending webhooks

Every service sends its webhooks to a source. A source has its own URL, token and adapter.

## Sources

Add sources on the **Sources** page of the dashboard:

1. Click **Add source**.
2. Fill in the form:

   | Field | Meaning |
   |---|---|
   | **Name** | Display name, for example `Main Proxmox`. The generic adapter uses it in its default title. |
   | **Slug** | Used in the ingest URL, for example `main-pve`. Leave it empty to generate it from the name. Only lowercase letters, digits and `-` are kept. |
   | **Type** | The adapter: Uptime Kuma, Proxmox VE, UniFi, Home Assistant, Sonarr / Radarr / *arr, or Generic JSON |
   | **Field mapping (JSON)** | Only for Generic JSON. See [Generic adapter](Generic-Adapter). |
   | **Store raw payloads** | Keeps the original webhook body with each alert log entry. Useful while setting up a source. |

3. Click **Create**.

The dashboard then shows the **Webhook URL**, the **Token**, and a **URL with token** for services that cannot set headers, with a hint for the selected service. **Copy the token now: it is shown only once.** Flarehook stores only a SHA-256 hash of it.

On the source's card:

- **Edit** changes the name, the field mapping and **Store raw payloads**. The slug and type cannot be changed; create a new source instead.
- **Disable** makes the source reject all requests with `401` until you enable it again.
- **New token** replaces the token. The old token stops working immediately. Use it if you lose the token.
- **Delete** removes the source. Webhooks sent to it are then rejected with `401`. Deleting a source also discards the alerts it had queued for a quiet hours digest or held back by flap damping, and removes its deduplication state. Past alert log entries stay until log retention removes them.

Create one source per service instance. Two Proxmox clusters, for example, should be two sources with different slugs and tokens.

## Ingest URL

```
POST https://flarehook.example.workers.dev/ingest/<source slug>
```

Only `POST` is accepted. Other methods return `404`.

## Passing the token

The token can be sent in four ways. Flarehook checks them in this order:

| Method | Example |
|---|---|
| Bearer token | `Authorization: Bearer <source token>` |
| Custom header | `X-Webhook-Token: <source token>` |
| HTTP Basic auth | Username: anything or empty, password: `<source token>` |
| Query parameter | `https://flarehook.example.workers.dev/ingest/kuma?token=<source token>` |

Use the bearer token or the `X-Webhook-Token` header when the service lets you set request headers. Use Basic auth for services that only offer a username and password, such as the arr apps. Use the query parameter only when nothing else is possible: URLs end up in logs, browser history and screenshots more often than headers do.

If an `Authorization: Bearer` header is present, its value is used and the other methods are not checked. A request that carries a wrong bearer token and a correct `?token=` is rejected.

With Basic auth only the password is used. The username is ignored.

## Request body

Flarehook accepts:

- A JSON body. The `Content-Type` header is not checked, so `application/json`, `text/plain` or no content type all work as long as the body is valid JSON.
- A form body, either `application/x-www-form-urlencoded` or `multipart/form-data`, with the JSON in a text field named `payload` or `data`. If both are present, `payload` is used. File uploads are not read.

The body can be at most 256 KiB. Larger requests are rejected with `413`, based on the `Content-Length` header or the actual body size. Other limits are listed on [Limits and hardening](Limits-and-Hardening).

## Responses

| Code | Body | Meaning |
|---|---|---|
| `202` | `{"status":"accepted","action":"...","fingerprint":"..."}` | The alert was parsed and processed |
| `400` | `{"error":"body must be JSON"}` | The body is not valid JSON, or a form body has no `payload` or `data` field |
| `400` | `{"error":"<adapter message>"}` | The adapter could not understand the payload, for example `Expected payload to be a JSON object` |
| `401` | `{"error":"unauthorized"}` | Missing or wrong token, unknown slug, or disabled source |
| `404` | `{"error":"not found"}` | Wrong path or method |
| `413` | `{"error":"payload too large"}` | Body over 256 KiB |
| `429` | `{"error":"rate limit exceeded"}` | More than 120 requests per minute for this source from one IP address. Sent with `Retry-After: 60`. See [Limits and hardening](Limits-and-Hardening#built-in-rate-limit). |
| `500` | `{"error":"source has an unknown adapter type"}` | The source's `adapter_type` is not one of the supported values |

Unknown slugs and wrong tokens get the same `401` response, so the response does not reveal which slugs exist. The rate limit is checked first, then the token, and only then is the body read.

### The `action` field

The `action` in a `202` response tells you what happened to the alert:

| Action | Meaning |
|---|---|
| `sent` | Delivery to one or more destinations has started. The final result (`sent`, `partial` or `failed`) is written to the alert log after the response. |
| `deduplicated` | Held back by [deduplication](Deduplication) |
| `queued_digest` | Matched rules are in [quiet hours](Routing-Rules#quiet-hours) with the `digest` action |
| `dropped` | Matched rules are in quiet hours with the `drop` action, or the matching rules have no destinations |
| `no_route` | No [routing rule](Routing-Rules) matched |

The `fingerprint` is the alert's deduplication key. See [Alert format](Alert-Format).

## Testing with curl

```sh
curl -X POST "https://flarehook.example.workers.dev/ingest/my-source" \
  -H "Authorization: Bearer <source token>" \
  -H "Content-Type: application/json" \
  -d @payload.json
```

A form body:

```sh
curl -X POST "https://flarehook.example.workers.dev/ingest/my-source" \
  -H "X-Webhook-Token: <source token>" \
  --data-urlencode 'payload={"title":"Test","status":"info"}'
```
