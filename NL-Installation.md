[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Installatie

Alle bestanden vind je onder **[Releases → nieuwste versie](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| Bestand | Voor wie | Opmerkingen |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | de meeste gebruikers | installeert alleen voor jouw gebruiker, **zonder beheerdersrechten**, met snelkoppeling in het Startmenu en op het bureaublad |
| `udm-wan-speed-monitor-<Version>-portable.zip` | USB-stick, zonder installatie | uitpakken en starten; instellingen en geschiedenis staan in de map `Daten` naast de EXE |
| `udm-wan-speed-monitor-<Version>.exe` | scripts, gevorderden | alleen het programma, instellingen in het gebruikersprofiel |
| `SHA256SUMS.txt` | iedereen | controlesommen van alle bestanden |

## Windows SmartScreen

De bestanden zijn nog niet digitaal ondertekend. Daarom kan Windows bij de eerste start „Windows heeft uw pc beschermd” melden.
Klik op **Meer informatie** en daarna op **Toch uitvoeren**.

## Download controleren (optioneel)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

De waarde moet overeenkomen met de regel in `SHA256SUMS.txt`.

## Waar staat wat?

| | MSI / losse EXE | Portable |
|---|---|---|
| Programma | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | uitgepakte map |
| Instellingen, geschiedenis, thema's, logboek | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | map `Daten` naast de EXE |

In de gegevensmap staan `config.json` (instellingen), `history.sqlite` (geschiedenis), `themes` (eigen thema's) en `monitor.log` (logboek).

## Bijwerken

- **Ingebouwd:** bij het starten kijkt de app op GitHub of er een nieuwe versie is, downloadt die als je dat wilt, controleert de controlesom en vervangt zichzelf. Er gebeurt niets zonder jouw bevestiging. De controle kun je in de instellingen uitschakelen.
- **Met de MSI:** start gewoon het nieuwe MSI-bestand; dat vervangt de oude versie. Instellingen, geschiedenis en automatisch starten blijven behouden.

## Verwijderen

- **MSI:** *Windows-instellingen → Apps → Geïnstalleerde apps → UDM WAN Speed Monitor → Verwijderen*. De autostart-vermelding wordt meteen mee verwijderd.
- **Portable:** map verwijderen.
- Instellingen en geschiedenis blijven in de gegevensmap staan, zodat een latere herinstallatie ze terugvindt. Wil je alles weg hebben, verwijder dan ook `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Starten vanuit de broncode

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # normaal starten
python -m wanmonitor --demo    # voorbeeldgegevens zonder router
```

Startopties: `--minimized` (in het systeemvak starten), `--demo` (voorbeeldgegevens), `--version`.
