[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Motywy

**9 wbudowanych motywów:** UniFi (domyślny), Silberpfeil, Neon, Graphit, Hell, Hoher Kontrast, Terminal i Hacker (z wyłączanym deszczem znaków). Do tego **Radler Labs** w stylu radler-labs.de, z dołączoną czcionką Martian Mono.
Jeśli chcesz, motyw może podążać za jasnym lub ciemnym trybem Windows.

## Edytor motywów

Zmieniaj na żywo każdy kolor, czcionkę, styl wykresu, układ, promień zaokrąglenia i krycie. Cofanie przez **Ctrl+Z**,
ostrzeżenie o kontraście według WCAG. Zapisuj własne motywy oraz importuj i eksportuj je jako `.udmtheme`.

## Własny motyw jako plik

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

Brakujące wartości są uzupełniane z motywu UniFi. Przy imporcie przejmowane są tylko znane klucze i prawidłowe kolory –
obcy plik nie może więc niczego zepsuć. Śmiało dziel się swoimi motywami w [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions).
