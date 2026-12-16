# Deduplication

Deduplication decides whether an alert that matched a [routing rule](Routing-Rules) should be sent now. It holds back repeats, always lets recoveries through, and damps services that flap between up and down.

## Fingerprints

Every alert has a fingerprint: a readable key that identifies "the same problem". Each adapter builds it from stable parts of the payload, for example:

```
uptime-kuma:kuma:monitor:7
proxmox:pve:vzdump:pve1:backup-7f3a9c21-4e1b
arr:media:sonarr:health:indexerlongtermstatuscheck
```

A firing alert and its recovery share a fingerprint. Unrelated events do not. The adapter pages describe each format, and the [generic adapter](Generic-Adapter#fingerprint-template) lets you define your own.

Flarehook stores one state row per fingerprint in the `alert_state` table, keyed by the SHA-256 hash of the fingerprint. The readable fingerprint is stored next to it. The state records:

| Column | Meaning |
|---|---|
| `last_status` | Status of the last alert that was notified |
| `last_severity` | Severity of the last alert that was notified |
| `last_notified_at` | When that happened |
| `suppressed_count` | Alerts held back since then |
| `pending_json`, `pending_due_at` | An alert held by flap damping, see below |

"Notified" here means delivered, or queued for a digest. An alert that is dropped by quiet hours, or that matches only rules without destinations, does not update the state. See [Quiet hours and deduplication](Routing-Rules#quiet-hours-and-deduplication).

State is per fingerprint, not per destination or rule.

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

A recovery (`resolved`) is always delivered when the last notified alert for its fingerprint was firing, even inside the cooldown. It carries the suppressed count, so you can see how many repeats were held back during the incident.

A recovery with no known incident is not delivered. This happens when:

- the firing alert was never received, for example because Flarehook was set up during the outage,
- the firing alert matched no rule (`no_route`), so no state was recorded,
- the firing alert was dropped by quiet hours, or
- the service reports success routinely, such as every successful [Proxmox backup](Proxmox-VE#severity-and-status).

These recoveries are logged as `deduplicated` and do not create state.

A second recovery after one was already notified is also not delivered.

### Escalation

A firing alert with a higher severity than the last notified one is always delivered, even inside the cooldown. For example, an [Uptime Kuma](Uptime-Kuma) monitor that goes from pending (`warning`) to down (`critical`).

### Info alerts

Alerts with the `info` status (grabs, imports, detections) are not part of an incident. An info alert with the same fingerprint as one notified within the cooldown is held back. Most adapters give one-off events unique fingerprints, so this rarely applies to them.

## Flap damping

A service that goes down, up, down, up in quick succession would otherwise send a notification for every change. Flarehook damps this:

1. The service goes down. The firing alert is delivered.
2. It comes back. The recovery is delivered (recoveries always are).
3. It goes down again within the cooldown, counted from the recovery. This firing alert is **held**: it is stored in `pending_json` with a due time at the end of the cooldown, and logged as `deduplicated`.
4. If the service recovers before the held alert is delivered, the recovery cancels the held alert. Nothing more is sent.
5. If no recovery arrives, the held alert is delivered once the cooldown has passed. A [scheduled job](Installation#scheduled-jobs) checks for due held alerts every five minutes, so delivery can come up to five minutes after the cooldown ends.

A released held alert goes through the routing rules as they are at that moment, and appears in the alert log as a normal entry. Its suppressed count covers the repeats held back before it, not the held alert itself.

Only the latest held alert per fingerprint is kept: another firing alert within the same cooldown replaces it.

Deleting a source discards its held alerts and removes its deduplication state. If a source with the same slug is created later, it starts with no known incidents, so a recovery for an alert sent before the deletion is not delivered.

Flap damping only applies after a recovery. A firing alert that follows an `info` notification for the same fingerprint is delivered, even within the cooldown. For example, an Uptime Kuma monitor that leaves maintenance and goes down at once is reported right away.

## Effective severity

Before routing, a recovery takes the higher of its own severity and the severity of the last notified alert for its fingerprint. A `resolved` alert that arrives with `info` severity after a `critical` incident is routed and logged as `critical`.

This keeps recoveries on the same routes as their incidents: a rule with **Minimum severity** set to Critical delivers both the outage and the recovery, and the [critical quiet hours bypass](Routing-Rules#critical-alerts) lets both through.

Firing and info alerts keep their own severity.

## Concurrent requests

The state is written before the notification is sent. If a service sends the same alert twice at nearly the same time, the second request sees the first one's state and is held back.

A delivery that fails still counts as notified. Its repeats are held back for the cooldown like any other.
