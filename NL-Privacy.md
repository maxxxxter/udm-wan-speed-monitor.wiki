[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Privacy

- Alle meetwaarden blijven in een SQLite-bestand **op je pc**. Geen account, geen cloud, geen telemetrie.
- Naar het internet gaan alleen de ping naar het ingestelde doel en de updatecontrole bij GitHub (uitschakelbaar).
- Webhook, MQTT, Prometheus en DNS-check werken alleen als je ze zelf inschakelt.
- De app maakt alleen via **HTTPS** verbinding met de router en controleert diens certificaat. Doorverwijzingen naar vreemde adressen worden geweigerd.
- Wachtwoord en API-sleutel worden versleuteld met Windows-DPAPI.
- Diagnose- en instellingenexport bevatten nooit wachtwoord, API-sleutel of webhook-adres.
- Het „open slotje” werkt alleen met wat de verkeersherkenning van de UDM meldt; inhoud ziet de app nooit.
