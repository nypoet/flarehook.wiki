# Alert format

Every adapter converts its payload into the same alert structure. Routing, deduplication and all destinations work on this structure only.

## Fields

| Field | Type | Meaning |
|---|---|---|
| `source` | string | Adapter that produced the alert: `uptime-kuma`, `proxmox`, `unifi`, `home-assistant`, `arr` or `generic` |
| `sourceInstance` | string | Slug of the source that received the webhook, for example `kuma`. This is what `match_source` in a [routing rule](Routing-Rules) compares against. |
| `fingerprint` | string | Stable, readable key used for [deduplication](Deduplication). An alert and its recovery share it. |
| `status` | string | `firing`, `resolved` or `info`, see below |
| `severity` | string | `critical`, `warning` or `info` |
| `title` | string | Short summary. At most 256 characters. |
| `message` | string | Longer text, may be empty. At most 4000 characters. |
| `url` | string, optional | Link to more detail, such as the monitored service or an event page |
| `tags` | object | String key/value pairs. Used for [tag matching](Routing-Rules#matching) and shown in notifications. |
| `timestamp` | string | ISO 8601 time of the event, from the payload when available, otherwise the time Flarehook received it |
| `raw` | any | The original payload. Only saved when the source has **Store raw payloads** turned on. |

Titles and messages that are too long are cut and end with `…`. An empty title becomes `Untitled alert`. Tags with empty values are left out.

## Status

| Status | Meaning | Examples |
|---|---|---|
| `firing` | A problem has started or is still ongoing | Monitor down, backup failed, health check failing |
| `resolved` | A problem has ended | Monitor up, next backup succeeded, health restored |
| `info` | A one-off event with no recovery | Download imported, person detected, package updates available |

## Severity

| Severity | Rank |
|---|---|
| `info` | lowest |
| `warning` | middle |
| `critical` | highest |

The rank is used for **Minimum severity** in routing rules and for escalation in deduplication.

Recoveries take the severity of the incident they resolve when that is higher than their own. See [Effective severity](Deduplication#effective-severity).

## Status labels

Destinations show a label based on status and severity:

| Status | Severity | Label |
|---|---|---|
| `resolved` | any | `Resolved` |
| `firing` | `critical` | `Critical` |
| `firing` | `warning` or `info` | `Warning` |
| `info` | any | `Info` |

The label appears in email subjects (`[Critical] Jellyfin is down`), ntfy titles, the Discord `Status` field, Slack and Telegram messages.

## Colors

Discord, Slack and email use these colors:

| Alert | Color |
|---|---|
| Resolved | `#30a46c` |
| Critical | `#e5484d` |
| Warning | `#f5a524` |
| Info | `#3b82f6` |

Resolved alerts are always green. Other alerts use the color of their severity, so an `info` status alert with `warning` severity is orange.

## Example

An Uptime Kuma monitor going down becomes:

```json
{
  "source": "uptime-kuma",
  "sourceInstance": "kuma",
  "fingerprint": "uptime-kuma:kuma:monitor:7",
  "status": "firing",
  "severity": "critical",
  "title": "Jellyfin is down",
  "message": "connect ECONNREFUSED 192.168.1.20:8096",
  "url": "http://192.168.1.20:8096",
  "tags": {
    "monitor": "Jellyfin",
    "monitor_type": "http",
    "target": "http://192.168.1.20:8096"
  },
  "timestamp": "2026-12-14T03:12:45.118Z"
}
```

## Alert log

Every alert that passes authentication and parsing is written to the `alert_logs` table:

| Column | Meaning |
|---|---|
| `fingerprint`, `source_slug`, `status`, `severity`, `title`, `message` | From the alert. `severity` is the effective severity. |
| `action_taken` | `sent`, `partial`, `failed`, `deduplicated`, `queued_digest`, `dropped` or `no_route` |
| `destinations_notified_json` | Per destination: `id`, `name`, `type`, `ok`, and `error` for failures. `retrying: true` while [retries](Troubleshooting#retries) are pending, and `attempts` once a retried delivery has finished. Digest entries show `queued: true`. |
| `raw_json` | Original payload when the source has **Store raw payloads** turned on, cut at 32,768 characters |
| `created_at` | Unix time in milliseconds |

Quiet hours digests are logged as their own entries, with `digest` as the source and a fingerprint of the form `digest:rule:<rule id>:destination:<destination id>`.

The [daily cleanup](Installation#scheduled-jobs) removes entries older than the **Keep alert log for (days)** setting.

See [Troubleshooting](Troubleshooting#reading-the-alert-log) for queries.
