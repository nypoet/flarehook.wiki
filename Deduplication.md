# Deduplication

Deduplication decides whether an alert that matched a [routing rule](Routing-Rules) is sent now. It holds back repeats, lets recoveries through, and damps services that flap between up and down.

## Fingerprints

Every alert has a fingerprint, a readable key for "the same problem", built by the adapter from stable parts of the payload:

```
uptime-kuma:kuma:monitor:7
proxmox:pve:vzdump:pve1:backup-7f3a9c21-4e1b
arr:media:sonarr:health:indexerlongtermstatuscheck
```

A firing alert and its recovery share a fingerprint; unrelated events do not. The adapter pages describe each format, and the [generic adapter](Generic-Adapter#fingerprint-template) lets you write your own.

The `alert_state` table has one row per fingerprint (keyed by its SHA-256 hash, with the readable fingerprint next to it), per fingerprint and not per rule or destination:

| Column | Meaning |
|---|---|
| `last_status` | Status of the last alert that was notified |
| `last_severity` | Severity of the last alert that was notified |
| `last_notified_at` | When that happened |
| `suppressed_count` | Alerts held back since then |
| `pending_json`, `pending_due_at` | An alert held by flap damping, see below |

"Notified" means delivered or queued for a digest. An alert dropped by quiet hours, or matching only rules without destinations, does not update the state. See [Quiet hours and deduplication](Routing-Rules#quiet-hours-and-deduplication).

## Cooldown

The cooldown is the shortest **Cooldown (seconds)** among the routing rules the alert matched. It is counted from `last_notified_at`.

## Decisions

| Last notified | New alert | Within cooldown | After cooldown |
|---|---|---|---|
| nothing | `firing` or `info` | sent | sent |
| nothing | `resolved` | not sent | not sent |
| `firing` | `firing`, same or lower severity | not sent (repeat) | sent |
| `firing` | `firing`, higher severity | sent (escalation) | sent |
| `firing` | `resolved` | sent | sent |
| `resolved` | `firing` | held (flap) | sent |
| `info` | `firing` | sent | sent |
| `resolved` or `info` | `resolved` | not sent; cancels a held alert | not sent; cancels a held alert |
| any | `info` | not sent (repeat) | sent |

"Sent" means the alert continues to delivery, the digest queue or a quiet hours drop, as the matching rules decide. "Not sent" alerts are logged with the action `deduplicated`.

### Repeats

A firing alert that repeats within the cooldown, at the same or a lower severity, is held back and counted in `suppressed_count`. The first repeat after the cooldown is delivered and starts a new cooldown.

### Suppressed count

When an alert is delivered after repeats were held back, the notification includes a line such as:

```
4 repeat notifications suppressed since the last message.
```

The count then resets to zero.

### Recoveries

A recovery is always delivered when the last notified alert for its fingerprint was firing, even inside the cooldown. It carries the suppressed count for the incident.

A recovery with no known incident is logged as `deduplicated`, without creating state. This happens when:

- the firing alert was never received, for example because Flarehook was set up during the outage,
- the firing alert matched no rule (`no_route`), so no state was recorded,
- the firing alert was dropped by quiet hours, or
- the service reports success routinely, such as every successful [Proxmox backup](Proxmox-VE#severity-and-status).

A second recovery after one was already notified is not delivered either.

### Escalation

A firing alert with a higher severity than the last notified one is always delivered, even inside the cooldown. For example, an [Uptime Kuma](Uptime-Kuma) monitor that goes from pending (`warning`) to down (`critical`).

### Info alerts

Info alerts (grabs, imports, detections) are not part of an incident. One with the same fingerprint as an alert notified within the cooldown is held back, but most adapters give one-off events unique fingerprints.

## Flap damping

A service that goes down and up repeatedly would send a notification for every change. Flarehook damps this:

1. The service goes down. The firing alert is delivered.
2. It comes back. The recovery is delivered (recoveries always are).
3. It goes down again within the cooldown, counted from the recovery. This firing alert is **held**: it is stored in `pending_json` with a due time at the end of the cooldown, and logged as `deduplicated`.
4. If the service recovers before the held alert is delivered, the recovery cancels the held alert. Nothing more is sent.
5. If no recovery arrives, the held alert is delivered by the next [scheduled run](Installation#scheduled-jobs) after the cooldown ends (within five minutes).

Details:

- A released alert goes through the routing rules as they are then, and appears in the alert log as a normal entry. Its suppressed count covers the repeats before it.
- Only the latest held alert per fingerprint is kept.
- Flap damping only applies after a recovery. A firing alert after an `info` notification is delivered at once, for example an Uptime Kuma monitor that leaves maintenance and goes down.
- Deleting a source discards its held alerts and state. A new source with the same slug starts with no known incidents, so recoveries for older alerts are not delivered.

## Effective severity

Before routing, a recovery takes the higher of its own severity and that of the last notified alert for its fingerprint. A `resolved` alert with `info` severity after a `critical` incident is routed and logged as `critical`. This keeps recoveries on the same routes as their incidents, including **Minimum severity** Critical rules and the [critical quiet hours bypass](Routing-Rules#critical-alerts).

Firing and info alerts keep their own severity.

## Concurrent requests

State is written before the notification is sent, so the second of two identical alerts arriving together is held back. A failed delivery still counts as notified.
