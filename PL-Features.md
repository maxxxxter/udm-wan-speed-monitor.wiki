[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Funkcje

## Podgląd na żywo
- Pobieranie, wysyłanie i ping **dla każdego WAN**, ze stanem aktywne, zapasowe lub offline, dostawcą i własną nazwą.
- Wykres z 5 minut, 1 godziny, 24 godzin, 7 lub 30 dni, pod nim historia pingu z maksimum i średnią.
- **Czas rzeczywisty** przez strumień zdarzeń UDM; jeśli przestanie działać, aplikacja regularnie odpytuje router.
- **Jednostki do wyboru:** automatycznie (kbit/s, Mbit/s, Gbit/s lub Mbps/Gbps), na stałe Mbit/s lub Gbit/s, MB/s, binarnie MiB/s.
- **Wykorzystanie taryfy:** „87% z 1 Gbit/s” i linia taryfy na wykresie.

## Małe wskaźniki
- **Ikona w zasobniku** z wartościami na żywo.
- **Mini okno** do przypięcia.
- **Wskaźnik na pasku zadań** tuż obok zegara.
- **Pinezka** na pasku tytułu: trzymaj okno na wierzchu albo odeślij je do tyłu.

Gdy żaden router już nic nie zgłasza, wszystkie wskaźniki pokazują „brak danych” zamiast starych wartości.

## Awarie i alarmy
- Powiadomienie Windows, gdy: łącze jest offline, wraca online, ruch przełącza się na inne łącze, UDM jest nieosiągalny.
- Alarmy przy zbyt niskim pobieraniu, zbyt wysokim pingu lub utracie pakietów przez ustawiony czas.
- Opcjonalnie przez **webhook** do ntfy, Discorda lub Home Assistant, z przyciskiem testu w ustawieniach.
- **Powiadomienie o nowym publicznym adresie IP**, opcjonalnie ostrzeżenie o nowych urządzeniach w sieci.

## Historia i statystyki
- Lokalna historia w SQLite (domyślnie 30 dni, do ustawienia do 365).
- Dostępność w każdym miesiącu, lista awarii z czasem trwania, ilość danych dziennie, **eksport CSV**.
- **Mapa cieplna według pory dnia:** kiedy łącze jest wolne?
- **Raport tygodniowy** jako HTML, **zużycie danych w miesiącu** z limitem i ostrzeżeniem przy 80 i 100%.

## Test prędkości i jakość
- **Test prędkości UDM** prosto z aplikacji.
- **Uczciwy test prędkości:** ruch innych urządzeń jest odliczany; zaplanowane testy czekają na spokojne łącze.
- **Ocena bufferbloat** od A+ do F przy każdym teście prędkości, **Doradca bufferbloat** do Smart Queues z porównaniem przed i po.
- **Ostrzeżenie o zatorze na żywo**, np. „Wysyłanie pełne (NAS Keller), ping +120 ms” albo „wąskie gardło u dostawcy”.
- Utrata pakietów i jitter mierzone na bieżąco; opcjonalnie **sygnalizator dla rozmów wideo i gier**.
- **Raport taryfy** jako HTML według kryteriów Bundesnetzagentur, niemieckiego regulatora telekomunikacji (nie zastępuje oficjalnego pomiaru łącza szerokopasmowego).
- **Test DNS:** porównanie Cloudflare, Google i Quad9.
- **Karta wyniku do udostępnienia:** ostatni test prędkości jako obraz w stylu twojego motywu.

## Urządzenia
- **Najwięksi odbiorcy:** kto właśnie zapycha łącze? Paski udziału, od 50% czerwone z błyskawicą, płomienie dla top 3, ikony urządzeń.
- **Otwarta kłódka:** jeśli urządzenie wysyła do internetu dużo nieszyfrowanego ruchu (HTTP, FTP, Telnet, poczta bez TLS), pojawia się kłódka z wyjaśnieniem. Aplikacja nie widzi treści, tylko to, co zgłasza rozpoznawanie ruchu UDM.

## Pozostałe
- [Kilka routerów](PL-Multiple-Routers) w jednym oknie, także jako router zapasowy.
- [Home Assistant (MQTT) i Prometheus](PL-Integrations).
- [Motywy](PL-Themes) z edytorem, 8 wbudowanych motywów.
- Interfejs w 11 językach, tryb przenośny, eksport diagnostyki, **oszczędzanie energii** przy zasilaniu z baterii.
- **Tryb demo** bez routera: opcja uruchomienia `--demo`.
