[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Instalacja

Wszystkie pliki znajdziesz w **[Releases → najnowsza wersja](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| Plik | Dla kogo | Uwagi |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | dla większości | instaluje tylko dla twojego użytkownika, **bez uprawnień administratora**, ze skrótem w menu Start i na pulpicie |
| `udm-wan-speed-monitor-<Version>-portable.zip` | pendrive, bez instalacji | rozpakuj i uruchom; ustawienia i historia są w folderze `Daten` obok pliku EXE |
| `udm-wan-speed-monitor-<Version>.exe` | skrypty, zaawansowani | sam program, ustawienia w profilu użytkownika |
| `SHA256SUMS.txt` | wszyscy | sumy kontrolne wszystkich plików |

## Windows SmartScreen

Pliki nie są jeszcze podpisane cyfrowo. Dlatego przy pierwszym uruchomieniu Windows może pokazać komunikat „System Windows ochronił ten komputer”.
Kliknij **Więcej informacji**, a potem **Uruchom mimo to**.

## Sprawdzenie pobranego pliku (opcjonalnie)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

Wartość musi się zgadzać z wierszem w `SHA256SUMS.txt`.

## Co gdzie leży?

| | MSI / pojedynczy EXE | Wersja przenośna |
|---|---|---|
| Program | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | rozpakowany folder |
| Ustawienia, historia, motywy, dziennik | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | folder `Daten` obok pliku EXE |

W folderze danych są `config.json` (ustawienia), `history.sqlite` (historia), `themes` (własne motywy) i `monitor.log` (dziennik).

## Aktualizacja

- **Wbudowana:** przy starcie aplikacja sprawdza na GitHubie, czy jest nowa wersja, na życzenie ją pobiera, weryfikuje sumę kontrolną i sama się podmienia. Nic nie dzieje się bez twojego potwierdzenia. Sprawdzanie można wyłączyć w ustawieniach.
- **Przez MSI:** po prostu uruchom nowy plik MSI, zastąpi on starą wersję. Ustawienia, historia i autostart zostają zachowane.

## Odinstalowanie

- **MSI:** *Ustawienia systemu Windows → Aplikacje → Zainstalowane aplikacje → UDM WAN Speed Monitor → Odinstaluj*. Wpis autostartu zostaje usunięty razem z aplikacją.
- **Wersja przenośna:** usuń folder.
- Ustawienia i historia zostają w folderze danych, żeby późniejsza ponowna instalacja mogła je odnaleźć. Jeśli chcesz usunąć wszystko, skasuj dodatkowo `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Uruchamianie z kodu źródłowego

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # zwykłe uruchomienie
python -m wanmonitor --demo    # przykładowe dane bez routera
```

Opcje uruchomienia: `--minimized` (start w zasobniku systemowym), `--demo` (przykładowe dane), `--version`.
