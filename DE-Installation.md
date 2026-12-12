[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Installation

Alle Dateien gibt es unter **[Releases → neueste Version](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| Datei | Für wen | Hinweise |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | die meisten | installiert nur für deinen Benutzer, **ohne Administratorrechte**, mit Startmenü- und Desktop-Verknüpfung |
| `udm-wan-speed-monitor-<Version>-portable.zip` | USB-Stick, ohne Installation | entpacken und starten; Einstellungen und Verlauf liegen im Ordner `Daten` neben der EXE |
| `udm-wan-speed-monitor-<Version>.exe` | Skripte, Fortgeschrittene | nur das Programm, Einstellungen im Benutzerprofil |
| `SHA256SUMS.txt` | alle | Prüfsummen aller Dateien |

## Windows SmartScreen

Die Dateien sind noch nicht digital signiert. Beim ersten Start kann Windows deshalb „Der Computer wurde durch Windows geschützt“ melden.
Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

## Download prüfen (optional)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

Der Wert muss mit der Zeile in `SHA256SUMS.txt` übereinstimmen.

## Wo liegt was?

| | MSI / einzelne EXE | Portabel |
|---|---|---|
| Programm | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | entpackter Ordner |
| Einstellungen, Verlauf, Themes, Protokoll | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | Ordner `Daten` neben der EXE |

Im Datenordner liegen `config.json` (Einstellungen), `history.sqlite` (Verlauf), `themes` (eigene Themes) und `monitor.log` (Protokoll).

## Aktualisieren

- **Eingebaut:** Die App prüft beim Start auf GitHub, ob es eine neue Version gibt, lädt sie auf Wunsch herunter, kontrolliert die Prüfsumme und ersetzt sich selbst. Nichts passiert ohne deine Bestätigung. Die Prüfung lässt sich in den Einstellungen abschalten.
- **Mit dem MSI:** einfach die neue MSI-Datei starten, sie ersetzt die alte Version. Einstellungen, Verlauf und Autostart bleiben erhalten.

## Deinstallieren

- **MSI:** *Windows-Einstellungen → Apps → Installierte Apps → UDM WAN Speed Monitor → Deinstallieren*. Der Autostart-Eintrag wird mit entfernt.
- **Portabel:** Ordner löschen.
- Einstellungen und Verlauf bleiben im Datenordner, damit eine spätere Neuinstallation sie wiederfindet. Wer alles entfernen möchte, löscht zusätzlich `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Aus dem Quellcode starten

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # normal starten
python -m wanmonitor --demo    # Beispieldaten ohne Router
```

Startoptionen: `--minimized` (im Infobereich starten), `--demo` (Beispieldaten), `--version`.
