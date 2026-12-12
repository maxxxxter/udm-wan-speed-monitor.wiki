[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Temas

**9 temas incluidos:** UniFi (predeterminado), Silberpfeil, Neon, Graphit, Hell (claro), Hoher Kontrast (alto contraste), Terminal y Hacker (con lluvia de caracteres desactivable). Además **Radler Labs**, con el aspecto de radler-labs.de y la fuente Martian Mono incluida.
Si quieres, el tema sigue el modo claro u oscuro de Windows.

## Editor de temas

Cambia en directo cada color, fuente, estilo de gráfico, diseño, radio de las esquinas y opacidad. Deshacer con **Ctrl+Z**,
aviso de contraste según WCAG. Guarda tus propios temas e impórtalos o expórtalos como `.udmtheme`.

## Tu propio tema como archivo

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

Los valores que falten se completan con los del tema UniFi. Al importar, solo se aceptan claves conocidas y colores válidos,
así que un archivo ajeno no puede causar ningún daño. Comparte tus temas en las [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
