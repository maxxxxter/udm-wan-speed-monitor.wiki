[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Temas

**9 temas integrados:** UniFi (padrão), Silberpfeil, Neon, Graphit, Hell, Hoher Kontrast, Terminal e Hacker (com chuva de caracteres que pode ser desligada). E também **Radler Labs**, no visual de radler-labs.de, com a fonte Martian Mono incluída.
Se quiser, o tema acompanha o modo claro ou escuro do Windows.

## Editor de temas

Altere ao vivo cada cor, fonte, estilo de gráfico, layout, raio dos cantos e opacidade. Desfazer com **Ctrl+Z**,
aviso de contraste segundo a WCAG. Salve temas próprios e importe ou exporte como `.udmtheme`.

## Tema próprio como arquivo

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

Valores ausentes são completados a partir do tema UniFi. Na importação, só chaves conhecidas e cores válidas são aceitas –
então um arquivo de terceiros não pode causar estrago. Fique à vontade para compartilhar seus temas nas [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
