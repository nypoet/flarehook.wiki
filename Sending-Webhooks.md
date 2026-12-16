# Sending webhooks

Every service sends its webhooks to a source, which has its own URL, token and adapter. Each [source page](Home#sources) has setup steps for its service.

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
4. Copy the **Webhook URL** and **Token**, or the **URL with token** for services that cannot set headers. **The token is shown only once**; Flarehook stores only its SHA-256 hash.
5. Click **Done**.

On the source's card:

- **Edit** changes the name, the field mapping and **Store raw payloads**. The slug and type cannot be changed; create a new source instead.
- **Disable** makes the source reject all requests with `401` until you enable it again.
- **New token** replaces the token. The old token stops working immediately. Use it if you lose the token.
- **Delete** removes the source; its webhooks then get `401`. Its queued digest alerts, held flap alerts and deduplication state are discarded. Past alert log entries stay until log retention removes them.

Create one source per service instance, for example two sources for two Proxmox clusters.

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

- Use a header when the service allows it.
- Use Basic auth for services that only offer a username and password, such as the arr apps. Only the password is used.
- Use the query parameter only when nothing else works: URLs end up in logs and screenshots more often than headers.

If an `Authorization: Bearer` header is present, only it is checked. A wrong bearer token with a correct `?token=` is rejected.

## Request body

Flarehook accepts:

- A JSON body, whatever the `Content-Type`.
- A form body (`application/x-www-form-urlencoded` or `multipart/form-data`) with the JSON in a text field named `payload` or `data`. `payload` wins if both are present. File uploads are not read.

The body can be at most 256 KiB, checked against `Content-Length` and the actual size (`413` otherwise). Other limits are on [Limits and hardening](Limits-and-Hardening).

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

Unknown slugs and wrong tokens get the same `401`, so slugs are not revealed. The rate limit is checked first, then the token, then the body is read.

### The `action` field

The `action` in a `202` response says what happened to the alert:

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
