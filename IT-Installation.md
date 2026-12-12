[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Installazione

Trovi tutti i file in **[Releases → ultima versione](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| File | Per chi | Note |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | la maggior parte degli utenti | si installa solo per il tuo utente, **senza diritti di amministratore**, con collegamenti nel menu Start e sul desktop |
| `udm-wan-speed-monitor-<Version>-portable.zip` | chiavetta USB, senza installazione | estrai e avvia; impostazioni e cronologia si trovano nella cartella `Daten` accanto all'EXE |
| `udm-wan-speed-monitor-<Version>.exe` | script, utenti esperti | solo il programma, impostazioni nel profilo utente |
| `SHA256SUMS.txt` | tutti | checksum di tutti i file |

## Windows SmartScreen

I file non hanno ancora una firma digitale. Per questo, al primo avvio Windows può mostrare "PC protetto da Windows".
Fai clic su **Ulteriori informazioni** e poi su **Esegui comunque**.

## Verificare il download (facoltativo)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

Il valore deve corrispondere alla riga in `SHA256SUMS.txt`.

## Dove si trova cosa?

| | MSI / singolo EXE | Portable |
|---|---|---|
| Programma | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | cartella estratta |
| Impostazioni, cronologia, temi, log | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | cartella `Daten` accanto all'EXE |

Nella cartella dei dati ci sono `config.json` (impostazioni), `history.sqlite` (cronologia), `themes` (i tuoi temi) e `monitor.log` (log).

## Aggiornare

- **Integrato:** all'avvio l'app controlla su GitHub se c'è una nuova versione, la scarica se lo desideri, verifica il checksum e si sostituisce da sola. Non succede nulla senza la tua conferma. Puoi disattivare il controllo nelle impostazioni.
- **Con l'MSI:** avvia semplicemente il nuovo file MSI, che sostituisce la versione precedente. Impostazioni, cronologia e avvio automatico vengono mantenuti.

## Disinstallare

- **MSI:** *Impostazioni di Windows → App → App installate → UDM WAN Speed Monitor → Disinstalla*. Viene rimossa anche la voce di avvio automatico.
- **Portable:** elimina la cartella.
- Impostazioni e cronologia restano nella cartella dei dati, così una reinstallazione successiva le ritrova. Se vuoi rimuovere tutto, elimina anche `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Avviare dal codice sorgente

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # avvio normale
python -m wanmonitor --demo    # dati di esempio senza router
```

Opzioni di avvio: `--minimized` (avvia nell'area di notifica), `--demo` (dati di esempio), `--version`.
