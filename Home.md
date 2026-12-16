# Flarehook

Flarehook is a homelab alert router and notification gateway that runs on Cloudflare Workers.

It receives webhooks from the services in your homelab, converts them into one common alert format, drops repeats, applies your routing rules, and sends what is left to Discord, Telegram, ntfy, Pushover, Slack or email. State is kept in a Cloudflare D1 database.

```
service --webhook--> /ingest/<source> --> adapter --> routing --> dedup --> destinations
                         (token)        (normalize)   (rules)     (D1)      (fan out)
```

Each source gets its own URL and token. The source's adapter turns the payload into a [unified alert](Alert-Format) with a stable fingerprint. [Routing rules](Routing-Rules) decide which destinations should receive it, [deduplication](Deduplication) decides whether it should be sent now, and delivery happens after the webhook has been answered with `202 Accepted`.

> Flarehook is in early development and has not had a stable release yet.

Sources, destinations and routing rules are managed in a web dashboard served by the same Worker, with a live alert log. Sign-in goes through Cloudflare Access or any OpenID Connect provider.

## Getting started

- [Installation](Installation)
- [Authentication](Authentication)
- [Sending webhooks](Sending-Webhooks)

## Sources

| Service | Adapter | Page |
|---|---|---|
| Uptime Kuma | `uptime-kuma` | [Uptime Kuma](Uptime-Kuma) |
| Proxmox VE 8.3+ | `proxmox` | [Proxmox VE](Proxmox-VE) |
| UniFi Alarm Manager | `unifi` | [UniFi](UniFi) |
| Home Assistant | `home-assistant` | [Home Assistant](Home-Assistant) |
| Sonarr, Radarr, Lidarr, Readarr, Prowlarr | `arr` | [Sonarr, Radarr and other arr apps](Sonarr-Radarr-and-other-arr-apps) |
| Anything that sends JSON | `generic` | [Generic adapter](Generic-Adapter) |

## Destinations

- [Discord](Discord)
- [Telegram](Telegram)
- [ntfy](ntfy)
- [Pushover](Pushover)
- [Slack](Slack)
- [Email](Email) (Cloudflare Email Routing)

## Concepts

- [Routing rules](Routing-Rules)
- [Deduplication](Deduplication)
- [Alert format](Alert-Format)

## Reference

- [Admin API](Admin-API)
- [Limits and hardening](Limits-and-Hardening)

## Help

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
