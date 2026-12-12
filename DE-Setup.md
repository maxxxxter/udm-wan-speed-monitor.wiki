[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Einrichtung

Die App braucht Lesezugriff auf deine UDM. Es gibt zwei Wege.

## Weg A: lokales Nur-Anzeigen-Konto (alle Versionen)

1. In UniFi unter *Einstellungen → Admins & Benutzer* einen neuen Admin anlegen.
2. **Nur lokaler Zugang** wählen (kein UI-Konto), Rolle **Nur Anzeigen** (View Only), **ohne Zwei-Faktor-Anmeldung**.
3. In der App *Einstellungen → Verbindung*: Router-IP (z. B. `192.168.1.1`), Benutzername und Passwort eintragen.

## Weg B: API-Schlüssel (UniFi Network ab Version 9)

1. In UniFi Network unter *Einstellungen → Control Plane → Integrationen* einen API-Schlüssel erzeugen.
2. In der App *Einstellungen → Verbindung* die Anmeldung **API-Schlüssel** wählen und den Schlüssel einfügen.

## Verbindung prüfen und speichern

Klicke auf **Verbindung testen**. Klappt es, **Speichern**. Die App erkennt alle WAN-Leitungen (WAN 1, 2, 3 …) selbst.

Passwort und API-Schlüssel werden mit Windows-DPAPI verschlüsselt gespeichert und sind nur unter deinem Windows-Konto auf diesem PC lesbar.

## Zertifikat

Beim ersten Verbinden merkt sich die App das HTTPS-Zertifikat der UDM und prüft es danach bei jeder Verbindung.
Ändert es sich (z. B. nach einem Firmware-Update), fragt die App nach, ob du dem neuen Zertifikat vertraust.
Siehe [Fehlerbehebung](DE-Troubleshooting).

## Sinnvolle weitere Einstellungen

| Seite | Was |
|---|---|
| Anzeige | Sprache (11 Sprachen), Theme, Einheiten, sichtbare Leitungen, eigene Namen je WAN, minimiert starten |
| Tarif und Volumen | gebuchte Bandbreite je Leitung (für „87 % von 1 Gbit/s“ und die Tarif-Linie), Monatslimit, Abrechnungstag |
| Benachrichtigungen | Download zu niedrig, Ping zu hoch, Paketverlust; Pause zwischen Alarmen; Webhook |
| System | Mit Windows starten (Autostart), Update-Prüfung, Einstellungen exportieren/importieren, Diagnose speichern |

Einstellungen aus Version 1.x werden beim ersten Start automatisch übernommen. Über *Einstellungen → System → Einstellungen exportieren … / importieren …* lassen sie sich auf einen anderen PC übertragen – ohne Passwörter, API-Schlüssel und Webhook-Adresse.
