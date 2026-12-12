[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Home Assistant, Prometheus und Webhooks

Alle Schnittstellen sind ab Werk **aus** und laufen nur, wenn du sie einschaltest.

## Home Assistant per MQTT

*Einstellungen → Weitergabe → MQTT*: Broker-Adresse, Port (Standard `1883`), optional Benutzer, Passwort und **TLS**.

- Die App meldet sich per **Auto-Discovery** an; die Sensoren erscheinen in Home Assistant von selbst.
- Themen: `udm_wan/state` (Messwerte), `udm_wan/status` (`online`/`offline`). Das Präfix `udm_wan` ist einstellbar.
- Veraltete Werte werden als offline gemeldet, nicht als alte Zahlen.

## Prometheus / Grafana

*Einstellungen → Weitergabe → Prometheus*: Endpunkt `http://<PC>:9877/metrics` (Port einstellbar).
Standardmäßig nur von diesem PC aus erreichbar (`127.0.0.1`); auf Wunsch im ganzen LAN.

| Metrik | Bedeutung |
|---|---|
| `udm_wan_download_bps` | aktueller Download in bit/s |
| `udm_wan_upload_bps` | aktueller Upload in bit/s |
| `udm_wan_latency_ms` | Ping laut UDM in ms |
| `udm_wan_up` | 1 = online, 0 = offline |
| `udm_wan_active` | 1 = trägt gerade den Verkehr |
| `udm_wan_period_bytes` | Datenmenge im Abrechnungszeitraum |

## Webhook (ntfy, Discord, Home Assistant)

*Einstellungen → Benachrichtigungen → Webhook (optional)*: Adresse eintragen und mit **Testen** prüfen; die Antwort des Dienstes erscheint daneben.
Alarme und Ausfall-Meldungen gehen dann zusätzlich an diese Adresse. Die Webhook-Adresse wird nie exportiert.
