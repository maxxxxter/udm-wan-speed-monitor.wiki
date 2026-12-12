[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Themes

**9 built-in themes:** UniFi (default), Silberpfeil, Neon, Graphit, Hell (light), Hoher Kontrast (high contrast), Terminal and Hacker (with character rain you can turn off). Plus **Radler Labs** in the look of radler-labs.de, with the bundled Martian Mono font.
If you like, the theme follows Windows light or dark mode.

## Theme editor

Change every color, font, graph style, layout, corner radius and opacity live. Undo with **Ctrl+Z**,
contrast warning according to WCAG. Save your own themes and import or export them as `.udmtheme`.

## Your own theme as a file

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

Missing values are filled in from the UniFi theme. On import, only known keys and valid colors are taken over –
so a file from someone else can't do any harm. Feel free to share your themes in the [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
