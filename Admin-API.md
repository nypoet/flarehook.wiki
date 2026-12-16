# Admin API

The dashboard is built on a JSON API under `/api/admin`. You can use the same API from scripts.

## Authentication

Every request goes through the same sign-in as the dashboard. See [Authentication](Authentication).

- **Cloudflare Access**: send the request through Access. For scripts, create an Access service token, allow it with a Service Auth policy on the Flarehook application, and send its `CF-Access-Client-Id` and `CF-Access-Client-Secret` headers.
- **OpenID Connect**: the API accepts the session cookie set by the sign-in flow. There are no separate API tokens.

Requests that change data are rejected with `403` when they carry an `Origin` header from a different site.

## Conventions

- Request bodies are JSON objects. Anything else gets `400` with `request body must be JSON` or `request body must be a JSON object`.
- Boolean fields must be JSON `true` or `false`. Other values get `400` with `boolean fields must be true or false`.
- IDs in paths are positive integers.
- Times (`created_at`, `updated_at`) are Unix time in milliseconds.

### Errors

| Code | Body | Meaning |
|---|---|---|
| `400` | `{"error":"<message>"}` | Validation failed. The message names the field. |
| `401` | `{"error":"unauthorized","login":"/auth/login"}` | Not signed in. `login` is only present in OIDC mode. |
| `403` | `{"error":"cross-origin request rejected"}` | Write from another origin |
| `404` | `{"error":"not found"}` | Unknown ID |
| `409` | `{"error":"a record with that slug already exists"}` | Duplicate source slug |
| `500` | `{"error":"authentication is not configured correctly"}` | Missing settings for the chosen `AUTH_MODE` |
| `500` | `{"error":"server misconfigured","message":"<message>"}` | Creating or updating a destination while `CHANNEL_SECRET_KEY` is missing or shorter than 32 characters. See [CHANNEL_SECRET_KEY](Installation#channel_secret_key). |

## Current user

### `GET /api/admin/me`

```json
{ "email": "admin@example.com", "name": "Admin", "via": "oidc", "authMode": "oidc" }
```

`via` is `access`, `oidc` or `dev` ([local development](Authentication#local-development)).

## Sources

### Source object

| Field | Type | Meaning |
|---|---|---|
| `id` | number | |
| `slug` | string | Used in the ingest URL |
| `name` | string | Display name |
| `adapter_type` | string | `uptime-kuma`, `proxmox`, `unifi`, `home-assistant`, `arr` or `generic` |
| `config` | object | Adapter options. Only the [generic adapter](Generic-Adapter) uses them. |
| `store_raw` | boolean | Keep raw payloads in the alert log |
| `enabled` | boolean | |
| `webhook_url` | string | Full ingest URL, built from the host the request was made to |
| `created_at`, `updated_at` | number | |

The token and its hash are never returned.

### `GET /api/admin/sources`

Returns `{"items": [<source>, ...], "adapterTypes": [...]}`, sorted by name.

### `POST /api/admin/sources`

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Up to 100 characters |
| `adapter_type` | yes | One of the adapter types |
| `slug` | no | Defaults to the name. Lowercased, with everything except `a-z` and `0-9` replaced by `-`, at most 64 characters. |
| `config` | no | Object. For `generic`, it is validated like the [generic adapter](Generic-Adapter#validation) config. |
| `store_raw` | no | Default `false` |
| `enabled` | no | Default `true` |

Returns `201`:

```json
{
  "source": { "id": 1, "slug": "kuma", "...": "..." },
  "token": "<source token>",
  "webhook_url": "https://flarehook.example.workers.dev/ingest/kuma",
  "webhook_url_with_token": "https://flarehook.example.workers.dev/ingest/kuma?token=<source token>"
}
```

This response is the only time the token is returned. Only its SHA-256 hash is stored.

### `PATCH /api/admin/sources/:id`

Accepts `name`, `config`, `store_raw` and `enabled`. Fields you leave out keep their value. The slug and adapter type cannot be changed. Returns `{"source": <source>}`.

### `POST /api/admin/sources/:id/token`

Generates a new token. The old token stops working at once. Returns `token`, `webhook_url` and `webhook_url_with_token`, like the create response.

### `DELETE /api/admin/sources/:id`

Returns `204`. Webhooks to the slug are then rejected with `401`.

The source's alerts that were queued for a quiet hours digest or held back by flap damping are discarded, and its deduplication state is removed. Existing alert log entries are kept until log retention removes them.

## Destinations

### Destination object

| Field | Type | Meaning |
|---|---|---|
| `id` | number | |
| `name` | string | |
| `type` | string | `discord`, `telegram`, `ntfy`, `pushover`, `signal`, `slack` or `email` |
| `enabled` | boolean | |
| `config` | object | Settings, with secret fields masked |
| `config_error` | string, optional | `Stored config cannot be decrypted. Check CHANNEL_SECRET_KEY.` when the settings cannot be read |
| `created_at`, `updated_at` | number | |

### Masked secrets

Secret fields are returned as the placeholder `••••••••` (eight bullet characters, U+2022) instead of their value:

| Type | Masked fields |
|---|---|
| `discord` | `webhookUrl` |
| `telegram` | `botToken` |
| `ntfy` | `token` |
| `pushover` | `appToken`, `userKey` |
| `signal` | `password`, `accessClientSecret` |
| `slack` | `webhookUrl` |
| `email` | none |

Empty secret fields are returned as they are.

### `GET /api/admin/destinations`

Returns `{"items": [<destination>, ...], "types": [...]}`, sorted by name.

### `POST /api/admin/destinations`

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Up to 100 characters |
| `type` | yes | Destination type |
| `config` | yes | Settings for the type, as listed on each destination page (for example [Discord](Discord#settings)) |
| `enabled` | no | Default `true` |

The config is validated by the destination type, and validation errors are returned as `400` with the message, for example `topic may only contain letters, digits, _ and -`. The config is then encrypted with `CHANNEL_SECRET_KEY`. Returns `201` with `{"destination": <destination>}`.

### `PATCH /api/admin/destinations/:id`

Accepts `name`, `config` and `enabled`. The type cannot be changed.

`config` is merged into the stored settings:

- Keys you leave out keep their stored value.
- Keys sent as the mask placeholder keep their stored value, so you can send back the object you received from `GET` with only some fields changed.
- To clear an optional field, send it as an empty string.

The merged settings are validated again before they are saved. Returns `{"destination": <destination>}`.

### `POST /api/admin/destinations/:id/test`

Sends an `info` alert titled `Test alert from Flarehook` to the destination, also when it is disabled. Returns `{"ok": true}` or `{"ok": false, "error": "<message>"}`. Test alerts do not go through routing or deduplication and are not written to the alert log.

### `DELETE /api/admin/destinations/:id`

Deletes the destination, removes its ID from every routing rule, and removes its entries from the digest queue. Returns `204`.

## Routing rules

### Rule object

| Field | Type | Default | Meaning |
|---|---|---|---|
| `id` | number | | |
| `name` | string | | Up to 100 characters |
| `priority` | integer | `100` | Lower runs first |
| `match_source` | string or null | `null` | Source slug, or `null` for any source |
| `match_min_severity` | string | `info` | `info`, `warning` or `critical` |
| `match_tags` | object | `{}` | Tag name to required value. Values must be strings. |
| `cooldown_seconds` | integer | `300` | 0 to 604800 (one week) |
| `quiet_hours_start` | string or null | `null` | `HH:MM` |
| `quiet_hours_end` | string or null | `null` | `HH:MM`. Must be set together with the start. |
| `quiet_hours_action` | string | `digest` | `drop` or `digest` |
| `quiet_hours_allow_critical` | boolean | `true` | |
| `stop_on_match` | boolean | `false` | |
| `destination_ids` | array of integers | `[]` | Duplicates are removed |
| `enabled` | boolean | `true` | |

See [Routing rules](Routing-Rules) for what each field does.

### `GET /api/admin/rules`

Returns `{"items": [<rule>, ...]}`, in evaluation order.

### `POST /api/admin/rules`

Takes the fields above. Only `name` is required. Returns `201` with `{"rule": <rule>}`.

### `PATCH /api/admin/rules/:id`

Takes any of the fields above. Fields you leave out keep their value. Returns `{"rule": <rule>}`.

### `POST /api/admin/rules/order`

```json
{ "ids": [3, 1, 2] }
```

Sets the priorities to 10, 20, 30 and so on in the given order. Returns `{"status": "ok"}`.

### `DELETE /api/admin/rules/:id`

Deletes the rule. Alerts it had queued for a digest stay queued and are sent with the next scheduled run. Returns `204`.

## Settings

### `GET /api/admin/settings`

```json
{ "timezone": "Europe/Berlin", "log_retention_days": 30 }
```

### `PUT /api/admin/settings`

Accepts either or both fields:

| Field | Rule |
|---|---|
| `timezone` | A valid IANA time zone name |
| `log_retention_days` | Integer from 1 to 365 |

Returns the settings after the update.

## Alert log

### `GET /api/admin/logs`

Returns log entries, newest first.

| Parameter | Meaning |
|---|---|
| `limit` | Entries to return, 1 to 200. Default 50. |
| `before` | Only entries with an `id` lower than this. Use for paging back. |
| `since` | Only entries with an `id` higher than this. Use for polling new entries. |
| `source` | Source slug |
| `severity` | `info`, `warning` or `critical` |
| `action` | `sent`, `partial`, `failed`, `deduplicated`, `queued_digest`, `dropped` or `no_route` |

Unknown `severity` and `action` values are ignored rather than rejected.

```json
{
  "items": [
    {
      "id": 812,
      "fingerprint": "uptime-kuma:kuma:monitor:7",
      "source_slug": "kuma",
      "status": "firing",
      "severity": "critical",
      "title": "Jellyfin is down",
      "message": "connect ECONNREFUSED 192.168.1.20:8096",
      "action_taken": "sent",
      "destinations": [{ "id": 1, "name": "Discord", "type": "discord", "ok": true }],
      "has_raw": false,
      "created_at": 1765681965118
    }
  ],
  "next_before": 763
}
```

Each item in `destinations` has `id`, `name`, `type` and `ok`, plus `error` for failures, `retrying: true` while [retries](Troubleshooting#retries) are pending, `attempts` once a retried delivery has finished, and `queued: true` for digest entries.

`next_before` is the `id` of the last entry when the page is full, and `null` otherwise. Pass it as `before` to get the next page.

To follow new entries, remember the highest `id` you have seen and request `?since=<id>`. The dashboard's **Alert log** does this every five seconds.

### `GET /api/admin/logs/:id/raw`

Returns the stored raw payload as JSON. Returns `404` when the entry has no raw payload (`has_raw` is `false`).

## Other endpoints

These are outside `/api/admin`. Flarehook does not ask for sign-in on them, although Cloudflare Access still applies to any path you have not bypassed:

| Endpoint | Meaning |
|---|---|
| `GET /api/health` | Returns `{"status":"ok"}`. Behind Access unless you bypass it, like the rest of the hostname. |
| `GET /ingest/check` | Returns `204` with no body and needs no token. The dashboard calls it without cookies to check that Cloudflare Access lets webhooks through. |
| `POST /ingest/<slug>` | Webhook intake, see [Sending webhooks](Sending-Webhooks) |
| `/auth/login`, `/auth/callback`, `POST /auth/logout` | OIDC sign-in, see [Authentication](Authentication#openid-connect). Return `404` in Access mode. |
