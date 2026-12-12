[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Thèmes

**9 thèmes intégrés :** UniFi (par défaut), Silberpfeil, Neon, Graphit, Hell (clair), Hoher Kontrast (contraste élevé), Terminal et Hacker (avec pluie de caractères désactivable). Et **Radler Labs**, au style de radler-labs.de, avec la police Martian Mono fournie.
Si tu le souhaites, le thème suit le mode clair ou sombre de Windows.

## Éditeur de thèmes

Modifie en direct chaque couleur, police, style de graphique, mise en page, rayon des coins et opacité. Annuler avec **Ctrl+Z**,
avertissement de contraste selon les WCAG. Enregistre tes propres thèmes, importe-les et exporte-les au format `.udmtheme`.

## Ton propre thème sous forme de fichier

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

Les valeurs manquantes sont complétées à partir du thème UniFi. À l’importation, seules les clés connues et les couleurs valides sont reprises –
un fichier d’origine inconnue ne peut donc rien abîmer. N’hésite pas à partager tes thèmes dans les [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
