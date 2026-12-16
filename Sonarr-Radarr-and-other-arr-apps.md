# Sonarr, Radarr and other arr apps

Reads the Webhook connection of Sonarr, Radarr, Lidarr, Readarr and Prowlarr, which share one payload envelope. Health issues become firing alerts that resolve when the app reports the check as restored. Grabs, imports and updates become `info` alerts.

## Setup

1. In Flarehook, open **Sources** and click **Add source**. Set **Name**, **Slug** (for example `media`) and **Type** **Sonarr / Radarr / \*arr**, then click **Create**. Copy the **Token**; it is shown only once.
2. In the app, go to **Settings** → **Connect** (in Prowlarr, **Settings** → **Notifications**).
3. Click **+** and choose **Webhook**.
4. Fill in:

   | Field | Value |
   |---|---|
   | **Name** | `Flarehook` |
   | **Notification Triggers** | The events you want, see below |
   | **URL** | `https://flarehook.example.workers.dev/ingest/media` |
   | **Method** | `POST` (Flarehook does not accept `PUT`) |
   | **Username** | leave empty |
   | **Password** | `<source token>` |

5. Click **Test**, then **Save**.

The apps send the password as HTTP Basic auth, which Flarehook reads as the token.

One source can serve all apps, or you can make one per app. The adapter tells the apps apart by payload and instance name, and puts the result in the `app` tag.

Useful triggers: **On Health Issue**, **On Health Restored**, **On Application Update** and **On Manual Interaction Required**. Grab and import triggers send a message per release, which is a lot for a large library; if you enable them, [route](Routing-Rules) them to a quieter destination.

## How fields map

| `eventType` | Status | Severity | Title |
|---|---|---|---|
| `Health` | `firing` | `critical` if `level` is `error`, otherwise `warning` | `<instance> health: issue` |
| `HealthRestored` | `resolved` | same rule as `Health` | `<instance> health: restored` |
| `Grab` | `info` | `info` | `<instance> grabbed <item>` |
| `Download` | `info` | `info` | `<instance> imported <item>`, or `upgraded` for upgrades |
| `ManualInteractionRequired` | `info` | `warning` | `<instance> needs manual import: <item>` |
| `ApplicationUpdate` | `info` | `info` | `<instance> updated to <new version>` |
| `Test` | `info` | `info` | `<instance> test notification` |
| any other event | `info` | `info` | `<instance> <event in words>: <item>` |

`<instance>` is the app's instance name (`instanceName`), or the detected app name when that is missing. `<item>` describes the series and episode (`Severance S02E04 - Woe's Hollow`), the movie and year (`Dune: Part Two (2024)`), or the artist and album.

| Alert field | Source |
|---|---|
| `message` | Health: the health message. Grab and manual import: the release title. Download: the imported file's relative path, or the release title. Update: the update message. |
| `url` | `wikiUrl` (health events link to the Servarr wiki), otherwise `applicationUrl` when set |

### Fingerprint

All fingerprints start with `arr:<source slug>:<instance>:`, where `<instance>` is the lowercased instance name.

| Event | Fingerprint ends with |
|---|---|
| `Health`, `HealthRestored` | `health:<check type>`, for example `health:indexerlongtermstatuscheck` |
| `Grab` | `grab:<download id>` |
| `Download` | `download:<item key>:<download id>` |
| `ManualInteractionRequired` | `manual:<download id>` |
| `ApplicationUpdate` | `update:<new version>` |
| `Test` | `test` |

The item key is built from IDs: `series-42-ep-3121` for an episode, `movie-118` for a movie, `artist-<id>-album-<id>` for music. For `Grab` and `ManualInteractionRequired`, the item key is used when the download ID is missing.

A health issue and its restore share the check type, so `HealthRestored` resolves the matching `Health` alert. Each download has its own fingerprint, so imports are never collapsed into each other.

### Tags

| Tag | Source |
|---|---|
| `app` | `sonarr`, `radarr`, `lidarr`, `readarr` or `prowlarr`, detected from the payload or the instance name. `arr` if unknown. |
| `instance` | Instance name |
| `event` | `eventType`, for example `Health`, `Grab`, `Download` |
| `quality` | Release quality, for example `Bluray-1080p`, when present |

To send only health events to your phone, match on `{"event": "Health"}` in one rule and `{"event": "HealthRestored"}` in another, or use a minimum severity of `warning`. See [Routing rules](Routing-Rules).

### Test notifications

The **Test** button sends an `info` alert with a fixed fingerprint. A second test within the cooldown is logged as `deduplicated`. If your rules require `warning` or higher, the test is logged as `no_route`.

## Example payloads

Health issue, from `test/fixtures/sonarr-health.json`:

```json
{
  "level": "warning",
  "message": "Indexers unavailable due to failures for more than 6 hours: Example Indexer",
  "type": "IndexerLongTermStatusCheck",
  "wikiUrl": "https://wiki.servarr.com/sonarr/system#indexers-are-unavailable-due-to-failures-for-more-than-6-hours",
  "eventType": "Health",
  "instanceName": "Sonarr",
  "applicationUrl": ""
}
```

| Field | Value |
|---|---|
| `fingerprint` | `arr:media:sonarr:health:indexerlongtermstatuscheck` |
| `status` | `firing` |
| `severity` | `warning` |
| `title` | `Sonarr health: issue` |
| `message` | `Indexers unavailable due to failures for more than 6 hours: Example Indexer` |

The same body with `"eventType": "HealthRestored"` resolves it.

Radarr grab, from `test/fixtures/radarr-grab.json` (shortened):

```json
{
  "movie": {
    "id": 118,
    "title": "Dune: Part Two",
    "year": 2024
  },
  "release": {
    "quality": "Bluray-1080p",
    "releaseTitle": "Dune.Part.Two.2024.1080p.BluRay.x264-EXAMPLE",
    "indexer": "Example Indexer"
  },
  "downloadClient": "SABnzbd",
  "downloadId": "SABnzbd_nzo_abc123",
  "eventType": "Grab",
  "instanceName": "Radarr",
  "applicationUrl": ""
}
```

| Field | Value |
|---|---|
| `status` | `info` |
| `title` | `Radarr grabbed Dune: Part Two (2024)` |
| `message` | `Dune.Part.Two.2024.1080p.BluRay.x264-EXAMPLE` |
| tags | `app: radarr`, `instance: Radarr`, `event: Grab`, `quality: Bluray-1080p` |
