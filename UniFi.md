# UniFi

The `unifi` adapter reads webhooks from UniFi Alarm Manager, used by UniFi Protect and UniFi Network 9 and newer.

Device state triggers (offline and online) become a firing alert and its recovery. Detection events (person, vehicle, motion and similar) become one-off `info` alerts that are never collapsed into each other.

## Flarehook side

On the **Sources** page of the dashboard, click **Add source**, choose the type **UniFi**, and give it a name and slug such as `unifi`. Click **Create**. Copy the **URL with token**: the token is shown only once.

## UniFi side

In Alarm Manager, create an alarm with the triggers you want and add a **Webhook** action with:

- Method: `POST`
- URL: `https://flarehook.example.workers.dev/ingest/unifi?token=<source token>`

UniFi alarm webhooks cannot set custom headers, so the token goes in the URL as a query parameter. This is the **URL with token** the dashboard shows when you create the source. See [Sending webhooks](Sending-Webhooks#passing-the-token).

Offline and online events for the same device are paired even when they come from different alarms, so you can use one alarm for "device offline" and another for "device online".

## How fields map

The adapter reads the first entry of `alarm.triggers`. Its `key` decides status and severity. The rows are checked from top to bottom:

| Trigger key | Status | Severity | Examples |
|---|---|---|---|
| ends in `offline`, `disconnected`, `down`, `lost`, `failed` or `failure` | `firing` | `warning` | `device_offline` |
| ends in `online`, `connected`, `up`, `restored` or `recovered` | `resolved` | `warning` | `device_online` |
| contains `tamper`, `intrusion` or `alarm` | `info` | `warning` | |
| anything else | `info` | `info` | `person`, `vehicle` |

### Fingerprint

Offline and online triggers:

```
unifi:<source slug>:<device>:<key root>:state
```

Other triggers:

```
unifi:<source slug>:<alarm name>:<device>:<trigger key>:<event>
```

| Part | Value |
|---|---|
| `device` | The trigger's `device` (a MAC address), lowercased |
| `key root` | The trigger key with the up/down word removed, so `device_offline` and `device_online` both become `device` |
| `alarm name` | `alarm.name`, lowercased with spaces and punctuation replaced by `-` |
| `trigger key` | The trigger key, lowercased |
| `event` | The event ID, or the trigger timestamp when there is no event ID |

The alarm name is not part of the offline/online fingerprint, so the alarm that reports a device offline and the alarm that reports it online do not need to match.

### Other fields

| Alert field | Source |
|---|---|
| `title` | `<alarm name>: <trigger key>`, with `_` and `-` shown as spaces |
| `message` | `<trigger key> on <device name or MAC>` (key shown with spaces), plus `(N triggers)` when the alarm fired for more than one trigger |
| `url` | `alarm.eventLocalLink` |
| `timestamp` | The trigger's timestamp, or the top-level `timestamp` |

Tags:

| Tag | Source |
|---|---|
| `alarm` | Alarm name |
| `trigger` | Trigger key |
| `device` | Device MAC |
| `device_name` | Device name, when the payload includes it |
| `event_id` | Event ID, when the payload includes it |

`eventLocalLink` points at your console's local address, so the link in a notification only opens from inside your network.

## Example payloads

Device offline, from `test/fixtures/unifi-device-offline.json`:

```json
{
  "alarm": {
    "name": "Garage AP offline",
    "sources": [{ "device": "74ACB9D4E5F6", "type": "include" }],
    "triggers": [
      {
        "key": "device_offline",
        "device": "74ACB9D4E5F6",
        "deviceName": "U6-Lite Garage",
        "timestamp": 1765680000000
      }
    ]
  },
  "timestamp": 1765680000412
}
```

| Field | Value |
|---|---|
| `fingerprint` | `unifi:unifi:74acb9d4e5f6:device:state` |
| `status` | `firing` |
| `severity` | `warning` |
| `title` | `Garage AP offline: device offline` |
| `message` | `device offline on U6-Lite Garage` |

The same payload with `"key": "device_online"` produces a `resolved` alert with the same fingerprint.

Person detection from UniFi Protect, from `test/fixtures/unifi-protect-person.json`:

```json
{
  "alarm": {
    "name": "Front porch person",
    "sources": [{ "device": "F4E2C6A1B2C3", "type": "include" }],
    "conditions": [{ "condition": { "type": "is", "source": "person" } }],
    "triggers": [
      {
        "key": "person",
        "device": "F4E2C6A1B2C3",
        "eventId": "675d1f0a01e3c203e4002a1b",
        "timestamp": 1765679912345
      }
    ],
    "eventPath": "/protect/events/event/675d1f0a01e3c203e4002a1b",
    "eventLocalLink": "https://192.168.1.1/protect/events/event/675d1f0a01e3c203e4002a1b"
  },
  "timestamp": 1765679912877
}
```

| Field | Value |
|---|---|
| `status` | `info` |
| `severity` | `info` |
| `title` | `Front porch person: person` |
| `url` | `https://192.168.1.1/protect/events/event/675d1f0a01e3c203e4002a1b` |

The event ID is part of the fingerprint, so every detection is a separate alert.
