[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Functies

## Live weergave
- Download, upload en ping **per WAN**, met status actief, reserve of offline, provider en eigen naam.
- Grafiek over 5 minuten, 1 uur, 24 uur, 7 of 30 dagen, met daaronder de pinggeschiedenis met piek en gemiddelde.
- **Realtime** via de event-stream van de UDM; valt die weg, dan vraagt de app de gegevens regelmatig op.
- **Eenheden naar keuze:** automatisch (kbit/s, Mbit/s, Gbit/s of Mbps/Gbps), vast Mbit/s of Gbit/s, MB/s, binair MiB/s.
- **Abonnementsgebruik:** „87 % van 1 Gbit/s” en een abonnementslijn in de grafiek.

## Kleine weergaven
- **Systeemvakpictogram** met live waarden.
- **Minivenster** om vast te pinnen.
- **Taakbalkweergave** direct naast de klok.
- **Punaise** in de titelbalk: venster op de voorgrond houden of naar achteren sturen.

Meldt geen enkele router zich meer, dan tonen alle weergaven „geen gegevens” in plaats van oude waarden.

## Storingen en alarmen
- Windows-melding bij: lijn offline, weer online, omschakeling naar een andere lijn, UDM niet bereikbaar.
- Alarmen bij te lage download, te hoge ping of pakketverlies gedurende een instelbare tijd.
- Optioneel via **webhook** naar ntfy, Discord of Home Assistant, met testknop in de instellingen.
- **Melding bij een nieuw openbaar IP-adres**, optioneel een waarschuwing bij nieuwe apparaten in het netwerk.

## Geschiedenis en statistieken
- Lokale geschiedenis in SQLite (standaard: 30 dagen, instelbaar tot 365).
- Beschikbaarheid per maand, storingslijst met duur, datavolume per dag, **CSV-export**.
- **Heatmap per tijdstip:** wanneer is de lijn traag?
- **Weekrapport** als HTML, **volume per maand** met limiet en waarschuwing bij 80 en 100 %.

## Snelheidstest en kwaliteit
- **Snelheidstest van de UDM** direct vanuit de app.
- **Eerlijke snelheidstest:** verkeer van andere apparaten wordt eruit gerekend; geplande tests wachten op een rustige lijn.
- **Bufferbloat-cijfer** A+ tot F bij elke snelheidstest, **Bufferbloat-adviseur** voor Smart Queues met voor-en-navergelijking.
- **Live opstoppingswaarschuwing**, bijv. „Upload vol (NAS Keller), ping +120 ms” of „knelpunt bij de provider”.
- Pakketverlies en jitter worden continu gemeten; optioneel een **verkeerslicht voor videobellen en gamen**.
- **Abonnementsrapport** als HTML volgens de criteria van de Bundesnetzagentur, de Duitse toezichthouder voor telecom (vervangt niet de officiële breedbandmeting).
- **DNS-check:** Cloudflare, Google en Quad9 vergeleken.
- **Resultaatkaart om te delen:** de laatste snelheidstest als afbeelding in de stijl van je thema.

## Apparaten
- **Grootverbruikers:** wie trekt de lijn op dit moment vol? Aandeelbalken, vanaf 50 % rood met bliksemschicht, vlammetjes voor de top 3, apparaatpictogrammen.
- **Open slotje:** stuurt een apparaat veel onversleuteld verkeer het internet op (HTTP, FTP, Telnet, mail zonder TLS), dan verschijnt een slotje met uitleg. De app ziet geen inhoud, alleen wat de verkeersherkenning van de UDM meldt.

## Overig
- [Meerdere routers](NL-Multiple-Routers) in één venster, ook als failover-router.
- [Home Assistant (MQTT) en Prometheus](NL-Integrations).
- [Thema's](NL-Themes) met editor, 8 ingebouwde thema's.
- Interface in 11 talen, portable modus, diagnose-export, **energiebesparing** op accu.
- **Demomodus** zonder router: startoptie `--demo`.
