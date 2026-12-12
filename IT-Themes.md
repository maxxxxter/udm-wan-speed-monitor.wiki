[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Temi

**9 temi integrati:** UniFi (predefinito), Silberpfeil, Neon, Graphit, Hell (chiaro), Hoher Kontrast (contrasto elevato), Terminal e Hacker (con pioggia di caratteri disattivabile). In più **Radler Labs**, nello stile di radler-labs.de, con il font Martian Mono incluso.
Se vuoi, il tema segue la modalità chiara o scura di Windows.

## Editor dei temi

Modifica in tempo reale ogni colore, carattere, stile del grafico, layout, raggio degli angoli e opacità. Annulla con **Ctrl+Z**,
avviso di contrasto secondo le WCAG. Salva i tuoi temi e importali o esportali come `.udmtheme`.

## Il tuo tema come file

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

I valori mancanti vengono completati dal tema UniFi. All'importazione vengono accettate solo chiavi note e colori validi –
quindi un file di terzi non può fare danni. Condividi pure i tuoi temi nelle [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
