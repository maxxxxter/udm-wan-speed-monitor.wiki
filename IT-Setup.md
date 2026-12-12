[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Configurazione

L'app ha bisogno dell'accesso in lettura alla tua UDM. Ci sono due modi.

## Metodo A: account locale View Only (tutte le versioni)

1. In UniFi, in *Settings → Admins & Users* (Impostazioni → Amministratori e utenti), crea un nuovo amministratore.
2. Scegli **Restrict to Local Access Only** (solo accesso locale, nessun account UI), ruolo **View Only** (sola visualizzazione), **senza autenticazione a due fattori**.
3. Nell'app, in *Impostazioni → Connessione*: inserisci l'IP del router (ad es. `192.168.1.1`), nome utente e password.

## Metodo B: chiave API (UniFi Network dalla versione 9)

1. In UniFi Network, in *Settings → Control Plane → Integrations* (Impostazioni → Control Plane → Integrazioni), genera una chiave API.
2. Nell'app, in *Impostazioni → Connessione*, scegli **Chiave API** come metodo di accesso e incolla la chiave.

## Provare e salvare la connessione

Fai clic su **Prova connessione**. Se funziona, fai clic su **Salva**. L'app riconosce da sola tutte le linee WAN (WAN 1, 2, 3 …).

Password e chiave API vengono salvate cifrate con DPAPI di Windows e sono leggibili solo con il tuo account Windows su questo PC.

## Certificato

Alla prima connessione l'app memorizza il certificato HTTPS della UDM e da lì in poi lo verifica a ogni connessione.
Se cambia (ad es. dopo un aggiornamento del firmware), l'app ti chiede se ti fidi del nuovo certificato.
Vedi [Risoluzione dei problemi](IT-Troubleshooting).

## Altre impostazioni utili

| Pagina | Cosa |
|---|---|
| Visualizzazione | lingua (11 lingue), tema, unità, linee visibili, nome personalizzato per ogni WAN, avvia ridotta a icona |
| Piano e volume | banda contrattuale per linea (per "87 % di 1 Gbit/s" e la linea del piano), limite mensile, giorno di fatturazione |
| Notifiche | download troppo basso, ping troppo alto, perdita di pacchetti; pausa tra un avviso e l'altro; webhook |
| Sistema | Avvia con Windows (avvio automatico), controllo aggiornamenti, esporta/importa impostazioni, salva diagnostica |

Le impostazioni della versione 1.x vengono importate automaticamente al primo avvio. Con *Impostazioni → Sistema → Esporta impostazioni … / Importa impostazioni …* puoi trasferirle su un altro PC – senza password, chiavi API e indirizzo webhook.
