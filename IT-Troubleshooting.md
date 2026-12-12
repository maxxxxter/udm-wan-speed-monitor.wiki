[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Risoluzione dei problemi

**Windows mostra un avviso all'avvio ("PC protetto da Windows").**
I file non sono ancora firmati. *Ulteriori informazioni → Esegui comunque*. Puoi verificarne l'autenticità con `SHA256SUMS.txt` ([Installazione](IT-Installation)).

**L'accesso non riesce.**
- L'account deve essere **locale** (nessun account UI/cloud) e **senza autenticazione a due fattori**.
- Basta il ruolo **View Only** (sola visualizzazione).
- In alternativa usa una **chiave API** (UniFi Network dalla versione 9), vedi [Configurazione](IT-Setup).

**"Certificato cambiato".**
Succede dopo un aggiornamento del firmware o con un nuovo certificato della UDM. Controlla se hai appena cambiato qualcosa tu; in quel caso, **Sì**.
Se il messaggio compare senza un motivo evidente, potrebbe anche trattarsi di un attacco nella rete – meglio **No** e controllare.

**"Nessun dato".**
La UDM non risponde da un po' (rete assente, UDM in riavvio, credenziali cambiate). L'app continua a provare e mostra i valori appena tornano disponibili.

**Manca una linea.**
Controlla in *Impostazioni → Visualizzazione* se è nascosta. Le nuove linee compaiono automaticamente appena la UDM le segnala.

**L'avvio automatico non funziona.**
In *Impostazioni → Sistema* disattiva e riattiva una volta "Avvia con Windows" e salva. In Gestione attività, sotto *App di avvio*, controlla che la voce sia abilitata.

**Lo speedtest è diverso da quello nel browser.**
Lo speedtest gira sulla UDM stessa e misura l'intera linea; se altri dispositivi stanno scaricando contemporaneamente, l'app sottrae il loro traffico.

**Segnalare un problema.**
*Impostazioni → Sistema → Salva diagnostica …* crea un file senza password né chiavi. Allegalo con una breve descrizione a una
[issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues).
