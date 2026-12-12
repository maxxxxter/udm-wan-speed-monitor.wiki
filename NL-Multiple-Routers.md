[Overzicht](NL-Overview) · [Installatie](NL-Installation) · [Instellen](NL-Setup) · [Functies](NL-Features) · [Meerdere routers](NL-Multiple-Routers) · [Home Assistant & Prometheus](NL-Integrations) · [Thema's](NL-Themes) · [Probleemoplossing](NL-Troubleshooting) · [Privacy](NL-Privacy)

# Meerdere routers

Naast de hoofdrouter kun je **tot 4 extra routers** toevoegen, bijvoorbeeld thuis en kantoor in één venster.
De lijnen van extra routers verschijnen als eigen kaarten. Snelheidstest en grootverbruikers gelden voor de hoofdrouter.

## Router toevoegen

*Instellingen → Extra routers → Toevoegen*: naam, adres en inloggegevens (wachtwoord of API-sleutel), net als bij de [hoofdrouter](NL-Setup).

## Rol

| Rol | Gedrag |
|---|---|
| **Parallel** | draait gewoon mee, alle lijnen worden getoond |
| **Failover-router** | staat stand-by; de app meldt wanneer hij het verkeer overneemt en wanneer hij weer stand-by gaat |

Met **Aan/uit** zet je een router tijdelijk uit zonder hem te verwijderen.

## Vaste ID's (vanaf 2.0.2)

Elke extra router krijgt een vaste ID. Daaraan hangen zijn geschiedenis, de namen van zijn lijnen, abonnementen en volumelimieten.
Verwijder je een router, dan houden de andere alles. Een nieuw toegevoegde router erft niets van de verwijderde.
Lijnen van verwijderde routers verdwijnen uit de statistieken en het weekrapport.

## Verouderde waarden

Meldt een router een tijdje niets (minstens 30 seconden of vijf keer het opvraaginterval), dan toont de app zijn lijnen
zonder meetwaarden en met onbekende status. Oude getallen worden nooit als actueel doorgegeven – ook niet aan MQTT of Prometheus.
