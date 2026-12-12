[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Multiple routers

Besides your main router, you can add **up to 4 additional routers**, for example home and office in one window.
The lines of additional routers appear as separate cards. Speed test and top consumers apply to the main router.

## Adding a router

*Settings → Additional routers → Add*: name, address and credentials (password or API key), just like for the [main router](EN-Setup).

## Role

| Role | Behavior |
|---|---|
| **Parallel** | runs normally alongside, all lines are shown |
| **Failover router** | stays on standby; the app tells you when it takes over the traffic and when it goes back to standby |

With **On/off** you can temporarily disable a router without deleting it.

## Fixed IDs (2.0.2 and later)

Each additional router gets a fixed ID. Its history, line names, plans and volume limits are tied to it.
If you remove a router, the others keep everything. A newly added router inherits nothing from the removed one.
Lines of removed routers disappear from statistics and the weekly report.

## Stale values

If a router doesn't report for a while (at least 30 seconds or five times the polling interval), the app shows its lines
without readings and with an unknown status. Old numbers are never passed off as current – not to MQTT or Prometheus either.
