[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Home Assistant, Prometheus and webhooks

All interfaces are **off** by default and only run if you turn them on.

## Home Assistant via MQTT

*Settings → Sharing → MQTT*: broker address, port (default `1883`), optionally username, password and **TLS**.

- The app registers via **auto-discovery**; the sensors show up in Home Assistant by themselves.
- Topics: `udm_wan/state` (readings), `udm_wan/status` (`online`/`offline`). The prefix `udm_wan` can be changed.
- Stale values are reported as offline, not as old numbers.

## Prometheus / Grafana

*Settings → Sharing → Prometheus*: endpoint `http://<PC>:9877/metrics` (port configurable).
By default only reachable from this PC (`127.0.0.1`); on request across the whole LAN.

| Metric | Meaning |
|---|---|
| `udm_wan_download_bps` | current download in bit/s |
| `udm_wan_upload_bps` | current upload in bit/s |
| `udm_wan_latency_ms` | ping according to the UDM in ms |
| `udm_wan_up` | 1 = online, 0 = offline |
| `udm_wan_active` | 1 = currently carrying the traffic |
| `udm_wan_period_bytes` | data volume in the billing period |

## Webhook (ntfy, Discord, Home Assistant)

*Settings → Notifications → Webhook (optional)*: enter the address and check it with **Test**; the service's response appears next to it.
Alerts and outage notifications are then also sent to this address. The webhook address is never exported.
