# Uptime Kuma

The `uptime-kuma` adapter reads Uptime Kuma's Webhook notification with its default JSON body. A monitor going down and coming back up become a firing alert and its recovery, sharing one fingerprint.

## Flarehook side

On the **Sources** page of the dashboard, click **Add source**, choose the type **Uptime Kuma**, and give it a name and slug such as `kuma`. Click **Create** and copy the token: it is shown only once.

## Uptime Kuma side

1. Open **Settings > Notifications** and click **Setup Notification**.
2. Set **Notification Type** to **Webhook**.
3. Set **Post URL** to `https://flarehook.example.workers.dev/ingest/kuma`.
4. Set **Request Body** to **Preset - application/json**.
5. In **Additional Headers**, add the token:

   ```json
   {
     "Authorization": "Bearer <source token>"
   }
   ```

6. Click **Test**, then **Save**.
7. Enable the notification on the monitors that should use it. You can also tick **Apply on all existing monitors** when saving.

The **Preset - multipart/form-data** body also works: Uptime Kuma then sends the same JSON in a `data` field, which Flarehook reads. Do not use a custom body. The adapter expects the default fields.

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

Uptime Kuma keeps a monitor's `url` when you change the monitor's type or clone it, so a DNS monitor can still carry the URL of an unrelated web service. Reading only the field that belongs to the type keeps the link and the `target` tag pointing at what the monitor actually checks. Only HTTP-style targets become a link; host names, ports and container names appear as the `target` tag only.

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
