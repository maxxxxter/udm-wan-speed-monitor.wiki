[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Rozwiązywanie problemów

**Windows ostrzega przy uruchomieniu („System Windows ochronił ten komputer”).**
Pliki nie są jeszcze podpisane. *Więcej informacji → Uruchom mimo to*. Autentyczność sprawdzisz za pomocą `SHA256SUMS.txt` ([Instalacja](PL-Installation)).

**Logowanie się nie udaje.**
- Konto musi być **lokalne** (nie konto UI/chmurowe) i **bez uwierzytelniania dwuskładnikowego**.
- Rola **View Only** (tylko podgląd) wystarczy.
- Możesz też użyć **klucza API** (UniFi Network od 9), zobacz [Konfiguracja](PL-Setup).

**„Certyfikat się zmienił”.**
Dzieje się tak po aktualizacji firmware albo przy nowym certyfikacie UDM. Sprawdź, czy przed chwilą sam czegoś nie zmieniałeś; wtedy kliknij **Tak**.
Jeśli komunikat pojawia się bez wyraźnego powodu, może to być też atak w sieci – wtedy lepiej kliknij **Nie** i sprawdź, co się dzieje.

**„Brak danych”.**
UDM przez jakiś czas nie odpowiadał (brak sieci, UDM się restartuje, zmienione dane logowania). Aplikacja próbuje dalej i pokaże wartości, gdy tylko znów zaczną napływać.

**Brakuje łącza.**
Sprawdź w *Ustawienia → Wygląd*, czy nie jest ukryte. Nowe łącza pojawiają się automatycznie, gdy tylko UDM je zgłosi.

**Autostart nie działa.**
W *Ustawienia → System* wyłącz i ponownie włącz „Uruchamiaj z Windows”, a potem zapisz. W Menedżerze zadań w *Aplikacje autostartu* sprawdź, czy wpis jest włączony.

**Test prędkości różni się od wyniku w przeglądarce.**
Test prędkości działa na samym UDM i mierzy całe łącze; jeśli inne urządzenia w tym czasie coś pobierają, aplikacja odlicza ich ruch.

**Zgłaszanie problemu.**
*Ustawienia → System → Zapisz diagnostykę …* tworzy plik bez haseł i kluczy. Dołącz go z krótkim opisem do
[zgłoszenia (issue)](https://github.com/maxxxxter/udm-wan-speed-monitor/issues).
