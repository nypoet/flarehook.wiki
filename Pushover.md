# Pushover

Sends push notifications through the Pushover API, with a priority and sound per severity.

## Setup

1. Log in at [pushover.net](https://pushover.net). Copy **Your User Key** from the dashboard, or use a group key.
2. Create an application at [pushover.net/apps/build](https://pushover.net/apps/build), for example named "Flarehook", and copy its API token.
3. In Flarehook, open **Destinations** and click **Add destination**.
4. Enter a **Name**, set **Type** to **Pushover**, and fill in **Application token** and **User or group key**.
5. Optionally fill in the other [settings](#settings).
6. Click **Create**, then **Send test alert** on the destination.

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **Application token** | `appToken` | yes | API token of your Pushover application. Secret. |
| **User or group key** | `userKey` | yes | Your user key, or a group key. Secret. |
| **Device** | `device` | no | Device name from your device list. Empty sends to all devices. |
| **Use emergency priority for critical alerts** | `emergencyForCritical` | no | Critical alerts use emergency priority. Default off. In the API, only the JSON value `true` turns it on. |
| **Sound for critical alerts** | `sounds.critical` | no | Empty uses your default sound |
| **Sound for warnings** | `sounds.warning` | no | |
| **Sound for info alerts** | `sounds.info` | no | |
| **Sound for recoveries** | `sounds.resolved` | no | |

Secret fields are not shown again after saving. Leave them unchanged when editing to keep the stored value.

The sound fields suggest Pushover's built-in sounds as you type: `pushover`, `bike`, `bugle`, `cashregister`, `classical`, `cosmic`, `falling`, `gamelan`, `incoming`, `intermission`, `magic`, `mechanical`, `pianobar`, `siren`, `spacealarm`, `tugboat`, `alien`, `climb`, `persistent`, `echo`, `updown`, `vibrate` and `none`. A custom sound uploaded to your Pushover account also works.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "appToken": "<application token>",
  "userKey": "<user key>",
  "emergencyForCritical": true,
  "sounds": {
    "critical": "siren",
    "resolved": "magic"
  }
}
```

## Message format

| Pushover field | Content |
|---|---|
| `title` | Alert title, or `Resolved: <title>` for recoveries |
| `message` | Alert message, suppressed repeat count, tags as `name: value`, source, and URL |
| `url` | Alert URL, when there is one |
| `timestamp` | Alert timestamp |
| `priority` | See below |

### Priority

| Alert | Priority |
|---|---|
| Resolved | `0` (normal) |
| Critical | `1` (high), or `2` (emergency) with `emergencyForCritical` |
| Warning | `0` (normal) |
| Info | `-1` (low, no sound or vibration) |

Emergency notifications repeat every 60 seconds until acknowledged, for up to one hour (`retry` 60, `expire` 3600).

The sound is picked the same way: `resolved` for recoveries, otherwise the alert's severity.

## Limits

- Title 250 characters, message 1024. Longer text is cut and ends with `…`.
- Pushover limits messages per application per month. Rejected requests are logged as failed with Pushover's response.
