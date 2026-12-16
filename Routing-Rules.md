# Routing rules

Routing rules decide which destinations receive an alert, how long repeats are held back, and what happens during quiet hours.

An alert that matches no rule is logged as `no_route` and not delivered. To receive everything, create one rule with no filters.

## Managing rules

Rules are managed on the **Routing rules** page of the dashboard. Click **Add rule** to create one, and **Edit** or **Delete** on a rule's card to change it.

The list is shown in evaluation order. Use the up and down arrows on a card (**Move up**, **Move down**) to change the order. New rules are added at the bottom. Each card summarizes the rule: source, minimum severity, required tags, cooldown, quiet hours and destinations. Rules with **Stop after this rule** set show a `stop` badge.

## Rule fields

| Dashboard field | API field | Default | Meaning |
|---|---|---|---|
| **Name** | `name` | | Display name |
| (list order) | `priority` | `100` | Evaluation order. Lower numbers are evaluated first. Rules with the same priority are evaluated in the order they were created. |
| **Source** | `match_source` | **Any source** | Source to match. Empty (`null`) matches every source. |
| **Minimum severity** | `match_min_severity` | **Info** | Lowest severity that matches: Info, Warning or Critical |
| **Required tags** | `match_tags` | empty | Tags that must all be present with exactly these values. In the dashboard, one `key=value` per line. Empty matches any alert. |
| **Cooldown (seconds)** | `cooldown_seconds` | `300` | How long repeats of the same alert are held back, 0 to 604800. See [Deduplication](Deduplication). |
| **Quiet hours** | | off | Turns on the quiet hours fields below |
| **From** | `quiet_hours_start` | `22:00` in the dashboard | Start of quiet hours, `HH:MM` |
| **Until** | `quiet_hours_end` | `07:00` in the dashboard | End of quiet hours, `HH:MM` |
| **During quiet hours** | `quiet_hours_action` | digest | **Queue for a digest** (`digest`) or **Drop the notification** (`drop`) |
| **Send critical alerts anyway** | `quiet_hours_allow_critical` | on | Critical alerts are delivered during quiet hours |
| **Destinations** | `destination_ids` | none | Destinations to notify. Add a destination first. |
| **Stop after this rule** | `stop_on_match` | off | Rules below this one are skipped when it matches |
| **Enabled** | `enabled` | on | Disabled rules are skipped |

The API fields are described on the [Admin API](Admin-API#routing-rules) page.

## Matching

A rule matches when all of its conditions hold:

- **Source**: the rule is set to **Any source**, or to the source that received the alert. Internally the rule stores the source's slug, so a rule for the source `kuma` matches that source only, not every Uptime Kuma source.
- **Severity**: the alert's severity is at least the **Minimum severity**. The order is Info < Warning < Critical.
- **Tags**: every required tag exists in the alert's tags with exactly the same value. The comparison is case-sensitive.

Recoveries are matched with the severity of the incident they resolve, so a recovery reaches the same rules as the alert it clears. See [Deduplication](Deduplication#effective-severity).

The tags each adapter sets are listed on the adapter pages, for example the `type` tag on [Proxmox VE](Proxmox-VE#other-fields) and the `app` and `event` tags on the [arr apps](Sonarr-Radarr-and-other-arr-apps#tags).

## Evaluation order

Rules are evaluated from the top of the list to the bottom. **Every** matching rule applies, not only the first. The alert goes to the combined set of destinations of all matching rules, and each destination receives it once.

When a matching rule has **Stop after this rule** set, evaluation stops after it. Rules below it are not looked at.

Use **Stop after this rule** for specific rules placed above general ones, so an alert handled by the specific rule does not also hit the catch-all.

## Cooldown

Each rule has a cooldown, but an alert has one cooldown: **the shortest among all matching rules**. If a catch-all rule with a 300 second cooldown and a specific rule with 3600 seconds both match, the cooldown is 300 seconds.

To give some alerts a longer cooldown, keep the rule with the shorter cooldown from matching them: put the specific rule above it with **Stop after this rule**, or narrow the general rule.

A cooldown of `0` turns off repeat suppression for alerts that match the rule.

See [Deduplication](Deduplication) for what the cooldown does.

## Quiet hours

Quiet hours are set per rule with **From** and **Until**. The dashboard and the API require both or neither.

The window includes the start minute and excludes the end minute: `22:00` to `07:00` covers 22:00 through 06:59. If both times are the same, quiet hours never apply.

A window can cross midnight. If the start is later than the end, the window runs from the start to midnight and from midnight to the end. `23:00` to `07:00` is quiet at 23:30 and at 06:00, and not quiet at 07:00 or 12:00.

### Time zone

Times are read in the **Time zone** on the **Settings** page, an IANA name such as `Europe/Berlin` or `America/New_York`. The default is `UTC`.

### Drop or digest

When an alert matches a rule during its quiet hours:

| During quiet hours | What happens |
|---|---|
| **Drop the notification** | The alert is not sent to this rule's destinations |
| **Queue for a digest** | The alert is stored in the digest queue for each of this rule's destinations |

If one rule queues a destination for the digest and another matching rule delivers to the same destination right away, the alert is delivered right away and not queued.

### Digests

A [scheduled job](Installation#scheduled-jobs) runs every five minutes. Once a rule's quiet window has ended, it sends the alerts queued by that rule as one message per destination. With quiet hours from `23:00` to `07:00`, the digest goes out in the first run after 07:00 in the configured time zone.

The digest is an info message titled `Quiet hours digest: N alerts`, with the rule name as a `rule` tag. Each line shows the status label, title, source and local time of one alert:

```
• [Critical] Jellyfin is down (kuma, 02:14)
• [Resolved] Jellyfin is up (kuma, 02:31)
• [Warning] Sonarr health: issue (media, 03:05)
```

Up to 30 alerts are listed. Any further alerts are counted in a last line such as `…and 12 more.`

In the alert log, a digest appears as its own entry with the source `digest` and the result `sent` or `failed`. A failed digest is [retried](Troubleshooting#retries) like any other delivery.

Queued alerts are also sent with the next scheduled run, without waiting for the window to end, when the rule is disabled or deleted or its quiet hours are removed. If the destination is deleted, alerts queued for it are discarded. Alerts queued for a destination that is disabled when the digest is due are discarded as well.

If the source that sent an alert is deleted, its queued alerts are discarded.

Queued alerts that are still in the queue after 7 days are removed by the daily cleanup.

### Critical alerts

With **Send critical alerts anyway** turned on (the default), critical alerts ignore quiet hours and are delivered as usual. Recoveries of critical incidents count as critical, so they are let through too.

Turn it off to apply quiet hours to every alert.

### Quiet hours and deduplication

An alert that is **dropped** (nothing delivered and nothing queued) does not count as notified for [deduplication](Deduplication). Because the firing alert was never seen, its recovery is not sent on its own later: if no earlier notification for the same alert exists, the recovery is logged as `deduplicated`.

An alert that is **queued for a digest** counts as notified. Its repeats are held back during the cooldown, and its recovery is delivered as usual.

## Results

The result of routing is the `action` in the ingest response and in the alert log:

| Action | When |
|---|---|
| `no_route` | No rule matched |
| `deduplicated` | Rules matched, but [deduplication](Deduplication) held the alert back |
| `sent`, `partial`, `failed` | At least one destination was due for immediate delivery |
| `queued_digest` | Nothing to deliver now, at least one destination queued for the digest |
| `dropped` | Rules matched, but nothing to deliver or queue: quiet hours with **Drop the notification**, or the matching rules have no destinations |

## Examples

### Everything to one place

One rule, no filters:

| Field | Value |
|---|---|
| **Name** | `Everything` |
| **Destinations** | Discord |

Every alert from every source goes to Discord, with the default 300 second cooldown.

### Critical alerts to the phone at any time, the rest during the day

| Field | Rule A (top) | Rule B (below) |
|---|---|---|
| **Name** | `Critical to phone` | `Everything to Discord` |
| **Minimum severity** | Critical | Info |
| **Destinations** | Pushover | Discord |
| **Quiet hours** | off | on |
| **From** / **Until** | | `23:00` / `07:00` |
| **During quiet hours** | | Drop the notification |
| **Send critical alerts anyway** | | off |

A critical alert at 02:00 matches both rules. Rule A sends it to Pushover. Rule B is in quiet hours with critical alerts not allowed, so it is dropped for Discord. At 10:00 the same alert goes to both.

A warning at 02:00 matches only rule B and is dropped. Its recovery is not sent either, whenever it arrives, because the warning was never notified. Both appear in the alert log.

### Backups to email only

Send Proxmox backup results to email and nowhere else.

| Field | Rule A (top) | Rule B (below) |
|---|---|---|
| **Name** | `PVE backups` | `Everything` |
| **Source** | Proxmox source (`pve`) | Any source |
| **Required tags** | `type=vzdump` | |
| **Cooldown (seconds)** | `3600` | `300` |
| **Stop after this rule** | on | off |
| **Destinations** | Email | Discord |

A failed backup matches rule A, goes to email, and evaluation stops, so rule B never sees it. Because rule B does not match, its 300 second cooldown does not apply and the backup alert gets the 3600 second cooldown from rule A.

Without **Stop after this rule**, the backup alert would also go to Discord, and the shortest cooldown (300 seconds) would apply.

### Media events to a quiet channel

Send arr imports and grabs to a separate Discord channel without a cooldown, and health issues to the main channel. Two Discord destinations exist: "Main" and "Media".

| Field | Rule A (top) | Rule B (below) |
|---|---|---|
| **Name** | `Media health` | `Media activity` |
| **Source** | arr source (`media`) | arr source (`media`) |
| **Minimum severity** | Warning | Info |
| **Stop after this rule** | on | on |
| **Cooldown (seconds)** | `300` | `0` |
| **Destinations** | Main | Media |

Health issues and their recoveries (warning or critical) stop at rule A. Grabs and imports (info) fall through to rule B.
