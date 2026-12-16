# Flarehook

Flarehook is a homelab alert router and notification gateway that runs on Cloudflare Workers.

It receives webhooks from the services in your homelab, converts them into one common alert format, drops repeats, applies your routing rules, and sends what is left to Discord, Telegram, ntfy, Pushover, Signal, Slack or email. State is kept in a Cloudflare D1 database.

```
service --webhook--> /ingest/<source> --> adapter --> routing --> dedup --> destinations
                         (token)        (normalize)   (rules)     (D1)      (fan out)
```

Each source gets its own URL and token. Sources, destinations and routing rules are managed in a web dashboard served by the same Worker. Sign-in goes through Cloudflare Access or any OpenID Connect provider.

> Flarehook is in early development and has not had a stable release yet.

## Setup

To set up a new instance, follow **[Getting started](Getting-Started)**. It takes you from nothing to a test alert on your phone in seven steps.

For details, see:

- [Installation](Installation): deploy options, the database, variables, updating
- [Authentication](Authentication): Cloudflare Access and OpenID Connect
- [Sending webhooks](Sending-Webhooks): URLs, tokens and payload formats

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
- [Signal](Signal) (through your own signal-cli-rest-api)
- [Slack](Slack)
- [Email](Email) (Cloudflare Email Routing)

## Reference

- [Routing rules](Routing-Rules)
- [Deduplication](Deduplication)
- [Alert format](Alert-Format)
- [Admin API](Admin-API)
- [Limits and hardening](Limits-and-Hardening)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
