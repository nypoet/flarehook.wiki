# Home Assistant

The `home-assistant` adapter accepts alerts that your Home Assistant automations send with a `rest_command`. You decide the title, status and severity in the automation, so you can send anything from "garage door open" to "freezer temperature too high".

## Flarehook side

On the **Sources** page of the dashboard, click **Add source**, choose the type **Home Assistant**, and give it a name and slug such as `home-assistant`. Click **Create** and copy the token: it is shown only once.

## Home Assistant side

### Store the token

Add the token to `secrets.yaml`, including the `Bearer ` prefix:

```yaml
flarehook_auth: "Bearer <source token>"
```

### Add the rest_command

Add this to `configuration.yaml`, then restart Home Assistant:

```yaml
rest_command:
  flarehook:
    url: "https://flarehook.example.workers.dev/ingest/home-assistant"
    method: post
    content_type: "application/json"
    headers:
      authorization: !secret flarehook_auth
    payload: >-
      {{ {
        "title": title,
        "message": message | default(""),
        "status": status | default("info"),
        "severity": severity | default("info"),
        "entity_id": entity_id | default(""),
        "fingerprint": fingerprint | default(""),
        "tags": tags | default({})
      } | to_json }}
```

Building the payload with `to_json` takes care of quotes and line breaks in your text.

### Call it from an automation

```yaml
automation:
  - alias: "Garage door left open"
    triggers:
      - trigger: state
        entity_id: cover.garage_door
        to: "open"
        for: "00:15:00"
    actions:
      - action: rest_command.flarehook
        data:
          title: "Garage door open"
          message: "Open for 15 minutes"
          status: firing
          severity: warning
          entity_id: cover.garage_door
          tags:
            area: garage

  - alias: "Garage door closed"
    triggers:
      - trigger: state
        entity_id: cover.garage_door
        to: "closed"
    actions:
      - action: rest_command.flarehook
        data:
          title: "Garage door closed"
          status: resolved
          severity: warning
          entity_id: cover.garage_door
```

Both automations use the same `entity_id` and no `fingerprint`, so they share a fingerprint and the second one resolves the first.

## Payload fields

| Field | Required | Meaning |
|---|---|---|
| `title` | no | Alert title. Defaults to `<entity_id> changed`, or `Home Assistant alert` without an entity. |
| `message` | no | Alert body |
| `status` | no | `firing`, `resolved` or `info`. Any other value becomes `info`. |
| `severity` | no | `critical`, `warning` or `info`. Any other value becomes `info`. |
| `entity_id` | no | Entity the alert is about. Added as the `entity_id` tag. |
| `fingerprint` | no | Deduplication key. Defaults to `entity_id`, then to the title. |
| `url` | no | Link shown in notifications, for example a dashboard URL |
| `tags` | no | Object of extra tags. String and number values are kept. |
| `timestamp` | no | Unix seconds, Unix milliseconds or a date string. Defaults to the time Flarehook received the alert. |

The fingerprint is `home-assistant:<source slug>:<key>`, where the key is `fingerprint`, then `entity_id`, then the title (lowercased with spaces and punctuation replaced by `-`). Empty strings count as missing.

Use a fixed `fingerprint` when one alert covers several entities, for example `"fingerprint": "water-leak"` for all leak sensors.

A `resolved` alert is only delivered if an earlier `firing` alert with the same fingerprint was delivered. Send `info` for one-off events that have no recovery. See [Deduplication](Deduplication).

## Example payload

```json
{
  "title": "Garage door open",
  "message": "Open for 15 minutes",
  "status": "firing",
  "severity": "warning",
  "entity_id": "cover.garage_door",
  "tags": { "area": "garage" }
}
```

Resulting alert for a source with the slug `home-assistant`:

| Field | Value |
|---|---|
| `fingerprint` | `home-assistant:home-assistant:cover.garage_door` |
| `status` | `firing` |
| `severity` | `warning` |
| tags | `entity_id: cover.garage_door`, `area: garage` |
