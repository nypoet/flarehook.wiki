# Uptime Kuma

Reads Uptime Kuma's Webhook notification with its default JSON body. A monitor going down and coming back up become a firing alert and its recovery, sharing one fingerprint.

## Setup

1. In Flarehook, open **Sources** and click **Add source**. Set **Name**, **Slug** (for example `kuma`) and **Type** **Uptime Kuma**, then click **Create**. Copy the **Token**; it is shown only once.
2. In Uptime Kuma, open **Settings** → **Notifications** and click **Setup Notification**.
3. Set **Notification Type** to **Webhook**.
4. Set **Post URL** to `https://flarehook.example.workers.dev/ingest/kuma`.
5. Set **Request Body** to **Preset - application/json**.
6. In **Additional Headers**, enter:

   ```json
   {
     "Authorization": "Bearer <source token>"
   }
   ```

7. Click **Test**, then **Save**.
8. Turn the notification on for your monitors, or tick **Apply on all existing monitors** when saving.

**Preset - multipart/form-data** also works; Uptime Kuma then sends the same JSON in a `data` field. Do not use a custom body: the adapter expects the default fields.

## How fields map

| Heartbeat status | Alert status | Severity | Title |
|---|---|---|---|
| `0` (down) | `firing` | `critical` | `<monitor> is down` |
| `1` (up) | `resolved` | `critical` | `<monitor> is up` |
| `2` (pending) | `firing` | `warning` | `<monitor> is pending` |
| `3` (maintenance) | `info` | `info` | `<monitor> is maintenance` |
| anything else | `info` | `info` | `<monitor> is unknown` |

Recoveries keep the `critical` severity so they match the same [routing rules](Routing-Rules) as the outage.

| Alert field | Source |
|---|---|
| `fingerprint` | `uptime-kuma:<source slug>:monitor:<monitor id>` |
| `message` | `heartbeat.msg`, or the top-level `msg` if empty |
| `url` | The `target` (below) when it starts with `http` |
| `timestamp` | `heartbeat.time`, read as UTC |

Tags:

| Tag | Source |
|---|---|
| `monitor` | Monitor name |
| `monitor_type` | Monitor type, for example `http`, `ping`, `docker` |
| `target` | The address the monitor checks, taken from the field that belongs to its type (see below) |
| `ping` | Response time, for example `23 ms`, when present |

The `target` tag and the link depend on the monitor type:

| Monitor type | Target |
|---|---|
| `http`, `keyword`, `json-query`, `real-browser` | `monitor.url` |
| `port`, `gamedig`, `steam`, `mqtt`, `smtp` | `monitor.hostname:monitor.port` (the hostname alone if no port is set) |
| `ping`, `dns`, `tailscale-ping`, `snmp`, `radius` | `monitor.hostname` |
| `docker` | `monitor.docker_container` |
| `group`, `push` and all other types | none |

Uptime Kuma keeps a monitor's `url` when you change its type or clone it, so reading only the field for the type keeps the target accurate. Only HTTP-style targets become a link.

Because pending and down share a fingerprint, a monitor that goes from pending to down is an escalation from `warning` to `critical` and is always delivered. See [Deduplication](Deduplication).

### Test notifications

The **Test** button sends a body with no heartbeat and no monitor. It becomes an `info` alert titled `Uptime Kuma notification` with the fingerprint `uptime-kuma:<source slug>:message`. Pressing Test twice within the cooldown gives `deduplicated` the second time.

## Example payload

From `test/fixtures/uptime-kuma-down.json`, shortened:

```json
{
  "heartbeat": {
    "monitorID": 7,
    "status": 0,
    "time": "2026-12-14 03:12:45.118",
    "msg": "connect ECONNREFUSED 192.168.1.20:8096",
    "ping": null,
    "important": true
  },
  "monitor": {
    "id": 7,
    "name": "Jellyfin",
    "url": "http://192.168.1.20:8096",
    "hostname": null,
    "type": "http"
  },
  "msg": "[Jellyfin] [Down] connect ECONNREFUSED 192.168.1.20:8096"
}
```

Resulting alert for a source with the slug `kuma`:

| Field | Value |
|---|---|
| `fingerprint` | `uptime-kuma:kuma:monitor:7` |
| `status` | `firing` |
| `severity` | `critical` |
| `title` | `Jellyfin is down` |
| `message` | `connect ECONNREFUSED 192.168.1.20:8096` |
| `url` | `http://192.168.1.20:8096` |
| `timestamp` | `2026-12-14T03:12:45.118Z` |
