[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Home Assistant, Prometheus i webhooki

Wszystkie integracje są domyślnie **wyłączone** i działają tylko wtedy, gdy je włączysz.

## Home Assistant przez MQTT

*Ustawienia → Udostępnianie → MQTT*: adres brokera, port (domyślnie `1883`), opcjonalnie użytkownik, hasło i **TLS**.

- Aplikacja rejestruje się przez **auto-discovery**; czujniki same pojawiają się w Home Assistant.
- Tematy: `udm_wan/state` (wartości pomiarowe), `udm_wan/status` (`online`/`offline`). Prefiks `udm_wan` można zmienić.
- Nieaktualne wartości są zgłaszane jako offline, a nie jako stare liczby.

## Prometheus / Grafana

*Ustawienia → Udostępnianie → Prometheus*: endpoint `http://<PC>:9877/metrics` (port do ustawienia).
Domyślnie dostępny tylko z tego komputera (`127.0.0.1`); na życzenie w całej sieci LAN.

| Metryka | Znaczenie |
|---|---|
| `udm_wan_download_bps` | bieżące pobieranie w bit/s |
| `udm_wan_upload_bps` | bieżące wysyłanie w bit/s |
| `udm_wan_latency_ms` | ping według UDM w ms |
| `udm_wan_up` | 1 = online, 0 = offline |
| `udm_wan_active` | 1 = właśnie obsługuje ruch |
| `udm_wan_period_bytes` | ilość danych w okresie rozliczeniowym |

## Webhook (ntfy, Discord, Home Assistant)

*Ustawienia → Powiadomienia → Webhook (opcjonalnie)*: wpisz adres i sprawdź go przyciskiem **Testuj**; odpowiedź usługi pojawi się obok.
Alarmy i powiadomienia o awariach trafiają wtedy dodatkowo pod ten adres. Adres webhooka nigdy nie jest eksportowany.
