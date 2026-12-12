[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Thema's

**9 ingebouwde thema's:** UniFi (standaard), Silberpfeil, Neon, Graphit, Hell, Hoher Kontrast, Terminal en Hacker (met uitschakelbare tekenregen). Plus **Radler Labs** in de stijl van radler-labs.de, met het meegeleverde lettertype Martian Mono.
Als je wilt, volgt het thema de lichte of donkere modus van Windows.

## Thema-editor

Pas elke kleur, elk lettertype, de grafiekstijl, de indeling, de hoekradius en de dekking live aan. Ongedaan maken met **Ctrl+Z**,
contrastwaarschuwing volgens WCAG. Eigen thema's opslaan en als `.udmtheme` importeren en exporteren.

## Eigen thema als bestand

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

Ontbrekende waarden worden aangevuld vanuit het thema UniFi. Bij het importeren worden alleen bekende sleutels en geldige kleuren overgenomen –
een vreemd bestand kan dus geen kwaad. Deel je thema's gerust in de [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
