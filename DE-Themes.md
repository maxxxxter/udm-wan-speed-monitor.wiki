[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Themes

**9 eingebaute Themes:** UniFi (Standard), Silberpfeil, Neon, Graphit, Hell, Hoher Kontrast, Terminal und Hacker (mit abschaltbarem Zeichenregen). Dazu **Radler Labs** im Look von radler-labs.de, mit mitgelieferter Schrift Martian Mono.
Auf Wunsch folgt das Theme dem hellen oder dunklen Modus von Windows.

## Theme-Editor

Jede Farbe, Schrift, Graph-Stil, Layout, Ecken-Radius und Deckkraft live ändern. Rückgängig mit **Strg+Z**,
Kontrast-Warnung nach WCAG. Eigene Themes speichern sowie als `.udmtheme` importieren und exportieren.

## Eigenes Theme als Datei

```json
{
  "schema": 1,
  "name": "Mein Theme",
  "dark": true,
  "colors": { "background": "#05070c", "card": "#0f1724", "text": "#eff8ff", "down": "#39ff14", "up": "#00e5ff" },
  "graph_style": "area",
  "layout": "standard",
  "radius": 10
}
```

Fehlende Werte werden aus dem Theme UniFi ergänzt. Beim Import werden nur bekannte Schlüssel und gültige Farben übernommen –
eine fremde Datei kann also nichts anrichten. Teile deine Themes gern in den [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
