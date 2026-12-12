[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Instellen

De app heeft leestoegang tot je UDM nodig. Daarvoor zijn er twee manieren.

## Manier A: lokaal account met alleen leesrechten (alle versies)

1. Maak in UniFi onder *Settings → Admins & Users* een nieuwe admin aan.
2. Kies **alleen lokale toegang** (geen UI-account), rol **View Only** (alleen weergeven), **zonder tweestapsverificatie**.
3. Vul in de app onder *Instellingen → Verbinding* het IP van de router (bijv. `192.168.1.1`), de gebruikersnaam en het wachtwoord in.

## Manier B: API-sleutel (UniFi Network vanaf versie 9)

1. Maak in UniFi Network onder *Settings → Control Plane → Integrations* een API-sleutel aan.
2. Kies in de app onder *Instellingen → Verbinding* bij de aanmelding **API-sleutel** en plak de sleutel erin.

## Verbinding controleren en opslaan

Klik op **Verbinding testen**. Lukt dat, klik dan op **Opslaan**. De app vindt alle WAN-lijnen (WAN 1, 2, 3 …) zelf.

Wachtwoord en API-sleutel worden versleuteld met Windows-DPAPI opgeslagen en zijn alleen leesbaar onder jouw Windows-account op deze pc.

## Certificaat

Bij de eerste verbinding onthoudt de app het HTTPS-certificaat van de UDM en controleert het daarna bij elke verbinding.
Verandert het (bijv. na een firmware-update), dan vraagt de app of je het nieuwe certificaat vertrouwt.
Zie [Probleemoplossing](NL-Troubleshooting).

## Handige andere instellingen

| Pagina | Wat |
|---|---|
| Weergave | taal (11 talen), thema, eenheden, zichtbare lijnen, eigen namen per WAN, geminimaliseerd starten |
| Abonnement en volume | geboekte bandbreedte per lijn (voor „87 % van 1 Gbit/s” en de abonnementslijn), maandlimiet, factureringsdag |
| Meldingen | download te laag, ping te hoog, pakketverlies; pauze tussen alarmen; webhook |
| Systeem | Starten met Windows (automatisch starten), updatecontrole, instellingen exporteren/importeren, diagnose opslaan |

Instellingen uit versie 1.x worden bij de eerste start automatisch overgenomen. Met *Instellingen → Systeem → Instellingen exporteren … / Instellingen importeren …* zet je ze over naar een andere pc – zonder wachtwoorden, API-sleutels en webhook-adres.
