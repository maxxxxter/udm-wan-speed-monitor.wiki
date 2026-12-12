[Überblick](DE-Overview) · [Installation](DE-Installation) · [Einrichtung](DE-Setup) · [Funktionen](DE-Features) · [Mehrere Router](DE-Multiple-Routers) · [Home Assistant & Prometheus](DE-Integrations) · [Themes](DE-Themes) · [Fehlerbehebung](DE-Troubleshooting) · [Datenschutz](DE-Privacy)

# Mehrere Router

Neben dem Hauptrouter kannst du **bis zu 4 weitere Router** einbinden, zum Beispiel Zuhause und Büro in einem Fenster.
Die Leitungen weiterer Router erscheinen als eigene Karten. Speedtest und Großverbraucher gelten für den Hauptrouter.

## Router hinzufügen

*Einstellungen → Weitere Router → Hinzufügen*: Name, Adresse und Zugangsdaten (Passwort oder API-Schlüssel) wie beim [Hauptrouter](DE-Setup).

## Rolle

| Rolle | Verhalten |
|---|---|
| **Parallel** | läuft ganz normal mit, alle Leitungen werden angezeigt |
| **Ausfall-Router** | steht in Bereitschaft; die App meldet, wenn er den Verkehr übernimmt und wenn er wieder in Bereitschaft geht |

Mit **Ein/Aus** lässt sich ein Router vorübergehend abschalten, ohne ihn zu löschen.

## Feste Kennungen (ab 2.0.2)

Jeder weitere Router bekommt eine feste Kennung. Daran hängen sein Verlauf, die Namen seiner Leitungen, Tarife und Volumenlimits.
Entfernst du einen Router, behalten die übrigen alles. Ein neu hinzugefügter Router erbt nichts vom entfernten.
Leitungen entfernter Router verschwinden aus Statistik und Wochenbericht.

## Veraltete Werte

Meldet ein Router eine Weile nichts (mindestens 30 Sekunden bzw. das Fünffache des Abfrage-Intervalls), zeigt die App seine Leitungen
ohne Messwerte und mit unbekanntem Zustand an. Alte Zahlen werden nie als aktuell ausgegeben – auch nicht an MQTT oder Prometheus.
