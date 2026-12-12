[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Probleemoplossing

**Windows waarschuwt bij het starten („Windows heeft uw pc beschermd”).**
De bestanden zijn nog niet ondertekend. *Meer informatie → Toch uitvoeren*. De echtheid controleer je met `SHA256SUMS.txt` ([Installatie](NL-Installation)).

**Aanmelden mislukt.**
- Het account moet **lokaal** zijn (geen UI-/cloudaccount) en **zonder tweestapsverificatie**.
- Rol **View Only** (alleen weergeven) is genoeg.
- Gebruik anders een **API-sleutel** (UniFi Network vanaf 9), zie [Instellen](NL-Setup).

**„Certificaat gewijzigd”.**
Dat gebeurt na een firmware-update of bij een nieuw certificaat van de UDM. Kijk of je zelf net iets hebt veranderd; klik dan op **Ja**.
Verschijnt de melding zonder duidelijke reden, dan kan het ook een aanval op het netwerk zijn – klik dan liever op **Nee** en zoek het uit.

**„Geen gegevens”.**
De UDM heeft een tijdje niet geantwoord (netwerk weg, UDM start opnieuw op, inloggegevens gewijzigd). De app blijft het proberen en toont de waarden zodra ze weer binnenkomen.

**Er ontbreekt een lijn.**
Controleer onder *Instellingen → Weergave* of die verborgen is. Nieuwe lijnen verschijnen automatisch zodra de UDM ze meldt.

**Automatisch starten werkt niet.**
Zet onder *Instellingen → Systeem* „Starten met Windows” één keer uit en weer aan en sla op. Controleer in Taakbeheer onder *Opstart-apps* of de vermelding ingeschakeld is.

**Snelheidstest wijkt af van de browser.**
De snelheidstest draait op de UDM zelf en meet de hele lijn; als andere apparaten tegelijk downloaden, rekent de app hun verkeer eruit.

**Probleem melden.**
*Instellingen → Systeem → Diagnose opslaan …* maakt een bestand zonder wachtwoorden en sleutels. Voeg het met een korte beschrijving toe aan een
[issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues).
