[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Privacy

- Tutte le misurazioni restano in un file SQLite **sul tuo PC**. Nessun account, nessun cloud, nessuna telemetria.
- Verso internet vanno solo il ping verso la destinazione impostata e il controllo aggiornamenti su GitHub (disattivabile).
- Webhook, MQTT, Prometheus e test DNS funzionano solo se li attivi tu.
- L'app si collega al router solo tramite **HTTPS** e ne verifica il certificato. I reindirizzamenti verso altri indirizzi vengono rifiutati.
- Password e chiave API vengono cifrate con DPAPI di Windows.
- Le esportazioni della diagnostica e delle impostazioni non contengono mai password, chiave API o indirizzo webhook.
- Il "lucchetto aperto" valuta solo quello che segnala il riconoscimento del traffico della UDM; l'app non vede mai alcun contenuto.
