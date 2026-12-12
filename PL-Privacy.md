[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Prywatność

- Wszystkie wartości pomiarowe zostają w pliku SQLite **na twoim komputerze**. Bez konta, bez chmury, bez telemetrii.
- Do internetu trafiają tylko ping do ustawionego celu i sprawdzanie aktualizacji na GitHubie (można je wyłączyć).
- Webhook, MQTT, Prometheus i test DNS działają tylko wtedy, gdy sam je włączysz.
- Aplikacja łączy się z routerem wyłącznie przez **HTTPS** i sprawdza jego certyfikat. Przekierowania na obce adresy są odrzucane.
- Hasło i klucz API są szyfrowane przez Windows DPAPI.
- Eksport diagnostyki i ustawień nigdy nie zawiera hasła, klucza API ani adresu webhooka.
- „Otwarta kłódka” analizuje tylko to, co zgłasza rozpoznawanie ruchu UDM; treści aplikacja nigdy nie widzi.
