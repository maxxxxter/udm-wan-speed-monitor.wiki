[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Konfiguracja

Aplikacja potrzebuje dostępu do odczytu twojego UDM. Są na to dwa sposoby.

## Sposób A: lokalne konto tylko do odczytu (wszystkie wersje)

1. W UniFi w *Settings → Admins & Users* utwórz nowego administratora.
2. Wybierz **tylko dostęp lokalny** (bez konta UI), rolę **View Only** (tylko podgląd), **bez uwierzytelniania dwuskładnikowego**.
3. W aplikacji w *Ustawienia → Połączenie* wpisz IP routera (np. `192.168.1.1`), nazwę użytkownika i hasło.

## Sposób B: klucz API (UniFi Network od wersji 9)

1. W UniFi Network w *Settings → Control Plane → Integrations* wygeneruj klucz API.
2. W aplikacji w *Ustawienia → Połączenie* wybierz logowanie **Klucz API** i wklej klucz.

## Sprawdzenie i zapisanie połączenia

Kliknij **Testuj połączenie**. Jeśli się uda, kliknij **Zapisz**. Aplikacja sama wykryje wszystkie łącza WAN (WAN 1, 2, 3 …).

Hasło i klucz API są zapisywane w postaci zaszyfrowanej przez Windows DPAPI i można je odczytać tylko na twoim koncie Windows na tym komputerze.

## Certyfikat

Przy pierwszym połączeniu aplikacja zapamiętuje certyfikat HTTPS UDM i sprawdza go potem przy każdym połączeniu.
Jeśli się zmieni (np. po aktualizacji firmware), aplikacja zapyta, czy ufasz nowemu certyfikatowi.
Zobacz [Rozwiązywanie problemów](PL-Troubleshooting).

## Przydatne dodatkowe ustawienia

| Strona | Co |
|---|---|
| Wygląd | język (11 języków), motyw, jednostki, widoczne łącza, własne nazwy dla każdego WAN, uruchamiaj zminimalizowaną |
| Taryfa i limit danych | wykupiona przepustowość dla każdego łącza (do „87% z 1 Gbit/s” i linii taryfy), miesięczny limit, dzień rozliczenia |
| Powiadomienia | za niskie pobieranie, za wysoki ping, utrata pakietów; przerwa między alarmami; webhook |
| System | Uruchamiaj z Windows (autostart), sprawdzanie aktualizacji, eksport/import ustawień, zapis diagnostyki |

Ustawienia z wersji 1.x są przy pierwszym uruchomieniu przejmowane automatycznie. Przez *Ustawienia → System → Eksportuj ustawienia … / Importuj ustawienia …* przeniesiesz je na inny komputer – bez haseł, kluczy API i adresu webhooka.
