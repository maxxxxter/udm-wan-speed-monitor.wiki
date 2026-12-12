[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Datenschutz

- Alle Messwerte bleiben in einer SQLite-Datei **auf deinem PC**. Kein Konto, keine Cloud, keine Telemetrie.
- Ins Internet gehen nur der Ping zum eingestellten Ziel und die Update-Prüfung bei GitHub (abschaltbar).
- Webhook, MQTT, Prometheus und DNS-Check laufen nur, wenn du sie selbst einschaltest.
- Zum Router verbindet sich die App nur per **HTTPS** und prüft dessen Zertifikat. Umleitungen auf fremde Adressen werden abgelehnt.
- Passwort und API-Schlüssel werden mit Windows-DPAPI verschlüsselt.
- Diagnose- und Einstellungs-Export enthalten nie Passwort, API-Schlüssel oder Webhook-Adresse.
- Das „offene Schloss“ wertet nur aus, was die Verkehrserkennung der UDM meldet; Inhalte sieht die App nie.
