[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Fehlerbehebung

**Windows warnt beim Start („Der Computer wurde durch Windows geschützt“).**
Die Dateien sind noch nicht signiert. *Weitere Informationen → Trotzdem ausführen*. Die Echtheit prüfst du mit `SHA256SUMS.txt` ([Installation](DE-Installation)).

**Anmeldung schlägt fehl.**
- Konto muss **lokal** sein (kein UI-/Cloud-Konto) und **ohne Zwei-Faktor-Anmeldung**.
- Rolle **Nur Anzeigen** reicht.
- Alternativ einen **API-Schlüssel** verwenden (UniFi Network ab 9), siehe [Einrichtung](DE-Setup).

**„Zertifikat hat sich geändert“.**
Das passiert nach einem Firmware-Update oder einem neuen Zertifikat der UDM. Prüfe, ob du gerade selbst etwas geändert hast; dann **Ja**.
Kommt die Meldung ohne erkennbaren Grund, kann es auch ein Angriff im Netz sein – dann lieber **Nein** und nachsehen.

**„Keine Daten“.**
Die UDM hat eine Weile nicht geantwortet (Netz weg, UDM startet neu, Zugangsdaten geändert). Die App versucht es weiter und zeigt die Werte, sobald sie wieder kommen.

**Eine Leitung fehlt.**
Unter *Einstellungen → Anzeige* prüfen, ob sie ausgeblendet ist. Neue Leitungen erscheinen automatisch, sobald die UDM sie meldet.

**Autostart funktioniert nicht.**
Unter *Einstellungen → System* „Mit Windows starten“ einmal aus- und wieder einschalten und speichern. Im Task-Manager unter *Autostart-Apps* prüfen, ob der Eintrag aktiviert ist.

**Speedtest weicht vom Browser ab.**
Der Speedtest läuft auf der UDM selbst und misst die ganze Leitung; laden andere Geräte mit, rechnet die App deren Verkehr heraus.

**Problem melden.**
*Einstellungen → System → Diagnose speichern …* erzeugt eine Datei ohne Passwörter und Schlüssel. Bitte mit einer kurzen Beschreibung als
[Issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues) anhängen.
