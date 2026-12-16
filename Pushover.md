# Pushover

The `pushover` destination sends push notifications through the Pushover API, with priorities and sounds per severity.

## Configuration

On the **Destinations** page of the dashboard, click **Add destination**, enter a **Name**, choose the type **Pushover**, fill in the fields below and click **Create**.

| Dashboard field | API field | Required | Meaning |
|---|---|---|---|
| **Application token** | `appToken` | yes | API token of your Pushover application |
| **User or group key** | `userKey` | yes | Your user key, or a group key |
| **Device** | `device` | no | Send to one device only, by device name |
| **Use emergency priority for critical alerts** | `emergencyForCritical` | no | `true` to send critical alerts with emergency priority. Default `false`. |
| **Sound for critical alerts** | `sounds.critical` | no | Sound for critical alerts. Empty uses the default sound. |
| **Sound for warnings** | `sounds.warning` | no | Sound for warnings |
| **Sound for info alerts** | `sounds.info` | no | Sound for info alerts |
| **Sound for recoveries** | `sounds.resolved` | no | Sound for resolved alerts |

The JSON below is the `config` object used by the [admin API](Admin-API#destinations).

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

In the API, `emergencyForCritical` must be the JSON value `true`. Any other value, including the string `"true"`, is treated as `false`.

The sound fields suggest Pushover's built-in sound names as you type (`pushover`, `bike`, `bugle`, `cashregister`, `classical`, `cosmic`, `falling`, `gamelan`, `incoming`, `intermission`, `magic`, `mechanical`, `pianobar`, `siren`, `spacealarm`, `tugboat`, `alien`, `climb`, `persistent`, `echo`, `updown`, `vibrate` and `none`). You can also type the name of a custom sound uploaded to your Pushover account. Leave a field empty to use the default sound.

After saving, **Application token** and **User or group key** are never shown again. When you edit the destination, leave the field as it is to keep the stored value, or type a new one.

Use **Send test alert** on the destination's card to check the settings. It sends an info alert titled `Test alert from Flarehook` and shows the error if delivery fails.

## Getting the values

1. Log in at pushover.net. Your **user key** is shown on the main page.
2. Under **Your Applications**, create an application (for example "Flarehook") and copy its **API token**.
3. For `device`, use a device name from your device list.
4. For the sound fields, pick a suggested name or see Pushover's API documentation for the full list. Sounds you leave empty use your default sound.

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

Emergency notifications repeat every 60 seconds until you acknowledge them, for up to one hour (`retry` 60, `expire` 3600).

### Sounds

The sound is picked by alert type: `resolved` for recoveries, otherwise the alert's severity (`critical`, `warning` or `info`).

## Limits

- Title: 250 characters. Message: 1024 characters. Longer text is cut and ends with `…`.
- Pushover has a monthly message limit per application. Rejected requests are logged as failed deliveries with Pushover's response.
