# Proxmox VE

The `proxmox` adapter reads notifications from a Proxmox VE webhook notification target. Webhook targets are available in Proxmox VE 8.3 and newer.

A failed backup or replication job becomes a firing alert. The next successful run of the same job resolves it.

## Flarehook side

On the **Sources** page of the dashboard, click **Add source**, choose the type **Proxmox VE**, and give it a name and slug such as `pve`. Click **Create** and copy the token: it is shown only once.

## Proxmox VE side

### Add the webhook target

1. In the web UI, go to **Datacenter > Notifications**.
2. Under **Notification Targets**, click **Add > Webhook**.
3. Fill in the fields:

   | Field | Value |
   |---|---|
   | Endpoint Name | `flarehook` |
   | Method | `POST` |
   | URL | `https://flarehook.example.workers.dev/ingest/pve` |
   | Headers | `Content-Type`: `application/json` and `Authorization`: `Bearer {{ secrets.token }}` |
   | Secrets | `token`: `<source token>` |
   | Body | the template below |

4. Click **Add**.

Body template:

```
{
  "title": "{{ escape title }}",
  "message": "{{ escape message }}",
  "severity": "{{ severity }}",
  "timestamp": {{ timestamp }},
  "fields": {{ json fields }}
}
```

Use this template exactly. The adapter reads `title`, `message`, `severity`, `timestamp` and `fields`, and `fields.type`, `fields.hostname` and `fields.job-id` drive the fingerprint.

Storing the token as a secret keeps it out of the target's visible configuration.

### Add a matcher

A target only receives notifications that a notification matcher sends to it. Under **Notification Matchers**, edit an existing matcher and add `flarehook` to its targets, or add a new matcher that targets `flarehook`.

### Backup jobs

Backup jobs have a notification mode. If a job still sends mail through the legacy sendmail mode, its results do not reach the notification system and Flarehook never sees them. Set the job's notification mode to use the notification system.

## How fields map

### Severity and status

| Proxmox `severity` | Severity |
|---|---|
| `error` | `critical` |
| `warning` | `warning` |
| anything else (`info`, `notice`, ...) | `info` |

| Notification | Status |
|---|---|
| `warning` or `error` | `firing` |
| `info` for a backup (`vzdump`) or replication job | `resolved` (severity set to `critical`) |
| `info` for anything else | `info` |

A successful backup or replication run is a recovery. It keeps the `critical` severity so it follows the same [routing rules](Routing-Rules) as the failure.

Because it is a recovery, a successful run is only delivered when it follows a delivered failure of the same job. Routine successful backups are logged as `deduplicated` and do not send a notification. See [Deduplication](Deduplication).

### Fingerprint

```
proxmox:<source slug>:<type>:<hostname>:<subject>
```

| Part | Value |
|---|---|
| `type` | `fields.type`, for example `vzdump`, `replication`, `package-updates`. Defaults to `notification`. |
| `hostname` | `fields.hostname`, lowercased with other characters replaced by `-` |
| `subject` | `fields.job-id` when present. For backup and replication runs without a job ID (started by hand), `manual`. Otherwise the title, lowercased with spaces and punctuation replaced by `-`. |

All manual backups on one node share a fingerprint, so a successful manual backup resolves a failed manual backup on the same node.

### Other fields

| Alert field | Source |
|---|---|
| `title` | `title`, or `Proxmox <type> notification` |
| `message` | `message` |
| `timestamp` | `timestamp` (Unix seconds) |

Tags:

| Tag | Source |
|---|---|
| `type` | `fields.type` |
| `hostname` | `fields.hostname` |
| `job_id` | `fields.job-id` |
| `pve_severity` | The original Proxmox severity, lowercased |
| any other field | Every other entry in `fields`, with `-` replaced by `_` in the name |

Tags are useful in [routing rules](Routing-Rules), for example `{"type": "vzdump"}` to route only backup results.

## Example payload

From `test/fixtures/proxmox-backup-failed.json` (message shortened):

```json
{
  "title": "vzdump backup status (pve1.lan): backup failed",
  "message": "Details\n=======\nVMID    Name           Status    Time     Size\n101     home-assistant err       3s       0 B\n...",
  "severity": "error",
  "timestamp": 1765677606,
  "fields": {
    "hostname": "pve1",
    "job-id": "backup-7f3a9c21-4e1b",
    "type": "vzdump"
  }
}
```

Resulting alert for a source with the slug `pve`:

| Field | Value |
|---|---|
| `fingerprint` | `proxmox:pve:vzdump:pve1:backup-7f3a9c21-4e1b` |
| `status` | `firing` |
| `severity` | `critical` |
| `title` | `vzdump backup status (pve1.lan): backup failed` |
| tags | `type: vzdump`, `hostname: pve1`, `job_id: backup-7f3a9c21-4e1b`, `pve_severity: error` |

The next run of the same job with `"severity": "info"` produces a `resolved` alert with the same fingerprint.

A package update notice (`test/fixtures/proxmox-updates.json`) has `"type": "package-updates"` and `"severity": "info"`, and becomes an `info` alert.
