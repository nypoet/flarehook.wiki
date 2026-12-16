# Generic adapter

Maps any JSON payload to an alert with a field mapping you write. Use it for services without a built-in adapter, such as Gatus, Healthchecks.io, Grafana or your own scripts.

## Setup

1. In Flarehook, open **Sources** and click **Add source**. Set **Name**, **Slug** and **Type** **Generic JSON**. Leave **Field mapping (JSON)** empty for now and turn on **Store raw payloads**.
2. Click **Create**. Copy the **Token**; it is shown only once.
3. Point the service at the **Webhook URL** and pass the token in any of the ways in [Sending webhooks](Sending-Webhooks#passing-the-token).
4. Send a test from the service. Open the entry on the **Alert log** and click **Show raw payload**.
5. Write a [field mapping](#field-mapping) for that payload. Click **Edit** on the source, paste it into **Field mapping (JSON)** and click **Save**.
6. Send another test and check the title, status and fingerprint in the **Alert log**. Then turn **Store raw payloads** off again if you like.

The payload must be a JSON object or array. The mapping is checked when saved and again for each alert. In the [admin API](Admin-API#sources), it is the source's `config` field.

## Field mapping

```json
{
  "title": "monitor.name",
  "message": "msg",
  "status": "state",
  "severity": "level",
  "url": "link",
  "timestamp": "time",
  "fingerprint": "my-app:{{monitor.id}}",
  "tags": { "host": "monitor.host" },
  "statusMap": { "down": "firing", "up": "resolved" },
  "severityMap": { "high": "critical", "low": "info" },
  "defaults": { "status": "info", "severity": "warning", "title": "My app alert" }
}
```

Every key is optional. An empty object `{}` is valid, and an empty **Field mapping (JSON)** box is saved as `{}`: every alert then gets the default title, `info` status and `info` severity.

| Key | Type | Meaning |
|---|---|---|
| `title` | path | Alert title |
| `message` | path | Alert body |
| `status` | path | Value that decides the status, translated with `statusMap` |
| `severity` | path | Value that decides the severity, translated with `severityMap` |
| `url` | path | Link shown in notifications |
| `timestamp` | path | Event time. Unix seconds, Unix milliseconds, a numeric string or a date string. |
| `fingerprint` | template | Deduplication key, with `{{path}}` placeholders |
| `tags` | object | Tag name to path |
| `statusMap` | object | Payload value to `firing`, `resolved` or `info` |
| `severityMap` | object | Payload value to `critical`, `warning` or `info` |
| `defaults` | object | Fallback `status`, `severity` and `title` |

### Paths

A path points at a value inside the payload:

| Path | Reads |
|---|---|
| `msg` | `payload.msg` |
| `monitor.name` | `payload.monitor.name` |
| `alerts[0].status` | `status` of the first item in `alerts` |
| `items.0.id` | Same as `items[0].id` |

A missing segment gives an empty value. For `title`, `message`, `status`, `severity`, `url` and `timestamp`, the value must be a string or a number. Strings are trimmed, and empty strings, objects, arrays and booleans count as missing.

Tag values are converted to text: numbers and booleans as written, objects and arrays as JSON. Tags with an empty value are left out.

### Fingerprint template

`fingerprint` is a template, not a path. Each `{{path}}` is replaced with the value at that path; missing values become empty text.

```json
"fingerprint": "disk:{{host}}:{{mount}}"
```

The final fingerprint is `generic:<source slug>:<rendered template>`. Without a `fingerprint`, the title is used as the key.

The fingerprint must be the same for an alert and its recovery and different for unrelated problems. If the title changes between down and up (`Web is down`, `Web is up`), set a fingerprint from a stable ID.

### Status and severity

The status is resolved in this order:

1. The value at the `status` path, looked up in `statusMap`. If the exact value is not a key, its lowercase form is tried.
2. The value itself, if it is already `firing`, `resolved` or `info`.
3. `defaults.status`.
4. `info`.

Severity works the same way with `severity`, `severityMap` and `defaults.severity`.

Write map keys in lowercase to match any capitalization: `{"down": "firing"}` matches `down`, `DOWN` and `Down`, while a key `DOWN` only matches `DOWN`.

### Title

The title comes from the `title` path, then `defaults.title`, then `<source name> alert`.

### Validation

When you save, the dashboard shows `Mapping config is not valid JSON` if the text does not parse, and the messages below for other problems (the admin API returns them as `400`). The same check runs for each alert, and problems are returned to the sender as `400`.

| Message | Cause |
|---|---|
| `Source config is not valid JSON` | The stored mapping does not parse (only possible if it was written to the database directly) |
| `Generic adapter config must be an object` | The mapping is an array or a plain value |
| `"<key>" must be a string` | A path or `fingerprint` is not a string |
| `"tags" must be an object` (also `statusMap`, `severityMap`) | Wrong type |
| `"tags.<name>" must be a string` | A tag path is not a string |
| `statusMap values must be firing, resolved or info` | Invalid status in the map |
| `severityMap values must be critical, warning or info` | Invalid severity in the map |
| `"defaults" must be an object` | Wrong type |

Invalid values inside `defaults` are ignored rather than rejected.

## Example

A script posts this payload when a check fails:

```json
{
  "check": { "id": 9, "name": "Disk space", "host": "nas" },
  "output": "92% used",
  "state": "DOWN",
  "level": "p1",
  "items": [{ "id": "a" }]
}
```

Config:

```json
{
  "title": "check.name",
  "message": "output",
  "status": "state",
  "severity": "level",
  "fingerprint": "check-{{check.id}}",
  "tags": { "host": "check.host", "first": "items[0].id" },
  "statusMap": { "down": "firing", "up": "resolved" },
  "severityMap": { "p1": "critical" }
}
```

Resulting alert for a source with the slug `custom`:

| Field | Value |
|---|---|
| `fingerprint` | `generic:custom:check-9` |
| `status` | `firing` |
| `severity` | `critical` |
| `title` | `Disk space` |
| `message` | `92% used` |
| tags | `host: nas`, `first: a` |

When the script later posts the same check with `"state": "UP"`, the alert is `resolved` with the same fingerprint, and the recovery is delivered.

If a service you use needs more than the generic adapter offers, open an adapter request on GitHub with sample payloads.
