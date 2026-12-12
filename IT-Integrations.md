[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Home Assistant, Prometheus e webhook

Tutte le interfacce sono **disattivate** di fabbrica e funzionano solo se le attivi tu.

## Home Assistant tramite MQTT

*Impostazioni → Condivisione → MQTT*: indirizzo del broker, porta (predefinita `1883`), facoltativamente utente, password e **TLS**.

- L'app si registra tramite **auto-discovery**; i sensori compaiono da soli in Home Assistant.
- Topic: `udm_wan/state` (misurazioni), `udm_wan/status` (`online`/`offline`). Il prefisso `udm_wan` è modificabile.
- I valori non aggiornati vengono segnalati come offline, non come numeri vecchi.

## Prometheus / Grafana

*Impostazioni → Condivisione → Prometheus*: endpoint `http://<PC>:9877/metrics` (porta impostabile).
Per impostazione predefinita raggiungibile solo da questo PC (`127.0.0.1`); se vuoi, da tutta la LAN.

| Metrica | Significato |
|---|---|
| `udm_wan_download_bps` | download attuale in bit/s |
| `udm_wan_upload_bps` | upload attuale in bit/s |
| `udm_wan_latency_ms` | ping secondo la UDM in ms |
| `udm_wan_up` | 1 = online, 0 = offline |
| `udm_wan_active` | 1 = sta portando il traffico in questo momento |
| `udm_wan_period_bytes` | volume di dati nel periodo di fatturazione |

## Webhook (ntfy, Discord, Home Assistant)

*Impostazioni → Notifiche → Webhook (facoltativo)*: inserisci l'indirizzo e verificalo con **Prova**; la risposta del servizio compare accanto.
Da quel momento avvisi e segnalazioni di interruzione vengono inviati anche a questo indirizzo. L'indirizzo webhook non viene mai esportato.
