[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Home Assistant, Prometheus en webhooks

Alle koppelingen staan standaard **uit** en werken alleen als je ze zelf inschakelt.

## Home Assistant via MQTT

*Instellingen → Doorgeven → MQTT*: brokeradres, poort (standaard `1883`), optioneel gebruiker, wachtwoord en **TLS**.

- De app meldt zich aan via **auto-discovery**; de sensoren verschijnen vanzelf in Home Assistant.
- Topics: `udm_wan/state` (meetwaarden), `udm_wan/status` (`online`/`offline`). Het voorvoegsel `udm_wan` is instelbaar.
- Verouderde waarden worden als offline gemeld, niet als oude getallen.

## Prometheus / Grafana

*Instellingen → Doorgeven → Prometheus*: endpoint `http://<PC>:9877/metrics` (poort instelbaar).
Standaard alleen bereikbaar vanaf deze pc (`127.0.0.1`); als je wilt in het hele LAN.

| Metriek | Betekenis |
|---|---|
| `udm_wan_download_bps` | huidige download in bit/s |
| `udm_wan_upload_bps` | huidige upload in bit/s |
| `udm_wan_latency_ms` | ping volgens de UDM in ms |
| `udm_wan_up` | 1 = online, 0 = offline |
| `udm_wan_active` | 1 = verwerkt op dit moment het verkeer |
| `udm_wan_period_bytes` | datavolume in de factureringsperiode |

## Webhook (ntfy, Discord, Home Assistant)

*Instellingen → Meldingen → Webhook (optioneel)*: vul het adres in en controleer het met **Testen**; het antwoord van de dienst verschijnt ernaast.
Alarmen en storingsmeldingen gaan dan ook naar dit adres. Het webhook-adres wordt nooit geëxporteerd.
