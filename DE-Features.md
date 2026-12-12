[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Funktionen

## Live-Anzeige
- Download, Upload und Ping **je WAN**, mit Status aktiv, Reserve oder offline, Anbieter und eigenem Namen.
- Graph über 5 Minuten, 1 Stunde, 24 Stunden, 7 oder 30 Tage, darunter der Ping-Verlauf mit Spitze und Durchschnitt.
- **Echtzeit** über den Event-Stream der UDM; fällt er aus, fragt die App regelmäßig ab.
- **Einheiten nach Wahl:** automatisch (kbit/s, Mbit/s, Gbit/s oder Mbps/Gbps), fest Mbit/s oder Gbit/s, MB/s, binär MiB/s.
- **Tarif-Auslastung:** „87 % von 1 Gbit/s“ und eine Tarif-Linie im Graphen.

## Kleine Anzeigen
- **Infobereich-Symbol** mit Live-Werten.
- **Mini-Fenster** zum Anpinnen.
- **Taskleisten-Anzeige** direkt neben der Uhr.
- **Pin-Nadel** in der Titelleiste: Fenster vorne halten oder nach hinten schicken.

Meldet kein Router mehr, zeigen alle Anzeigen „keine Daten“ statt alter Werte.

## Ausfälle und Alarme
- Windows-Benachrichtigung bei: Leitung offline, wieder online, Umschaltung auf eine andere Leitung, UDM nicht erreichbar.
- Alarme bei zu niedrigem Download, zu hohem Ping oder Paketverlust über eine einstellbare Zeit.
- Optional per **Webhook** an ntfy, Discord oder Home Assistant, mit Test-Knopf in den Einstellungen.
- **Hinweis bei neuer öffentlicher IP**, optional Warnung bei neuen Geräten im Netz.

## Verlauf und Statistik
- Lokaler Verlauf in SQLite (Standard: 30 Tage, einstellbar bis 365).
- Verfügbarkeit pro Monat, Ausfall-Liste mit Dauer, Datenmenge je Tag, **CSV-Export**.
- **Heatmap nach Tageszeit:** Wann ist die Leitung langsam?
- **Wochenbericht** als HTML, **Volumen pro Monat** mit Limit und Warnung bei 80 und 100 %.

## Speedtest und Qualität
- **Speedtest der UDM** direkt aus der App.
- **Ehrlicher Speedtest:** Verkehr anderer Geräte wird herausgerechnet; geplante Tests warten auf eine ruhige Leitung.
- **Bufferbloat-Note** A+ bis F bei jedem Speedtest, **Ratgeber** für Smart Queues mit Vorher-nachher-Vergleich.
- **Live-Stauwarnung**, z. B. „Upload voll (NAS Keller), Ping +120 ms“ oder „Engpass beim Anbieter“.
- Paketverlust und Jitter laufend gemessen; optional **Ampel für Videocall und Gaming**.
- **Tarif-Bericht** als HTML nach den Kriterien der Bundesnetzagentur (ersetzt nicht die offizielle Breitbandmessung).
- **DNS-Check:** Cloudflare, Google und Quad9 im Vergleich.
- **Ergebnis-Karte zum Teilen:** der letzte Speedtest als Bild im Look deines Themes.

## Geräte
- **Großverbraucher:** Wer zieht gerade die Leitung voll? Anteilsbalken, ab 50 % rot mit Blitz, Flammen für die Top 3, Gerätesymbole.
- **Offenes Schloss:** Schickt ein Gerät viel unverschlüsselten Verkehr ins Internet (HTTP, FTP, Telnet, Mail ohne TLS), erscheint ein Schloss mit Erklärung. Die App sieht keine Inhalte, nur was die Verkehrserkennung der UDM meldet.

## Sonstiges
- [Mehrere Router](DE-Multiple-Routers) in einem Fenster, auch als Ausfall-Router.
- [Home Assistant (MQTT) und Prometheus](DE-Integrations).
- [Themes](DE-Themes) mit Editor, 8 eingebaute Themes.
- Oberfläche in 11 Sprachen, portabler Modus, Diagnose-Export, **Stromsparmodus** im Akkubetrieb.
- **Demo-Modus** ohne Router: Startoption `--demo`.
