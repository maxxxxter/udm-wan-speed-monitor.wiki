[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Funzioni

## Visualizzazione in tempo reale
- Download, upload e ping **per ogni WAN**, con stato attiva, riserva o offline, provider e nome personalizzato.
- Grafico su 5 minuti, 1 ora, 24 ore, 7 o 30 giorni, con sotto la cronologia del ping con picco e media.
- **Tempo reale** tramite il flusso di eventi della UDM; se si interrompe, l'app interroga il router a intervalli regolari.
- **Unità a scelta:** automatiche (kbit/s, Mbit/s, Gbit/s o Mbps/Gbps), fisse in Mbit/s o Gbit/s, MB/s, binarie MiB/s.
- **Utilizzo del piano:** "87 % di 1 Gbit/s" e una linea del piano nel grafico.

## Visualizzazioni compatte
- **Icona nell'area di notifica** con valori in tempo reale.
- **Mini finestra** da fissare.
- **Indicatore sulla barra delle applicazioni** proprio accanto all'orologio.
- **Puntina** nella barra del titolo: tieni la finestra in primo piano o mandala dietro.

Se nessun router invia più dati, tutte le visualizzazioni mostrano "nessun dato" invece di valori vecchi.

## Interruzioni e avvisi
- Notifica di Windows quando: una linea va offline, torna online, il traffico passa su un'altra linea, la UDM non è raggiungibile.
- Avvisi per download troppo basso, ping troppo alto o perdita di pacchetti per un periodo impostabile.
- Facoltativamente tramite **webhook** a ntfy, Discord o Home Assistant, con pulsante di prova nelle impostazioni.
- **Segnalazione di un nuovo IP pubblico**, avviso facoltativo per nuovi dispositivi in rete.

## Cronologia e statistiche
- Cronologia locale in SQLite (predefinito: 30 giorni, impostabile fino a 365).
- Disponibilità mensile, elenco delle interruzioni con durata, volume di dati giornaliero, **esportazione CSV**.
- **Heatmap per fascia oraria:** quando è lenta la linea?
- **Report settimanale** in HTML, **volume mensile** con limite e avviso all'80 e al 100 %.

## Speedtest e qualità
- **Speedtest della UDM** direttamente dall'app.
- **Speedtest onesto:** il traffico degli altri dispositivi viene sottratto; i test pianificati aspettano che la linea sia tranquilla.
- **Voto bufferbloat** da A+ a F a ogni speedtest, **consulente** per le Smart Queues con confronto prima/dopo.
- **Avviso di congestione in tempo reale**, ad es. "Upload pieno (NAS Keller), ping +120 ms" o "collo di bottiglia presso il provider".
- Perdita di pacchetti e jitter misurati di continuo; facoltativo il **semaforo per videochiamate e gaming**.
- **Report sul contratto** in HTML secondo i criteri della Bundesnetzagentur (l'Agenzia federale tedesca delle reti) – non sostituisce la misurazione ufficiale della banda larga.
- **Test DNS:** Cloudflare, Google e Quad9 a confronto.
- **Scheda del risultato da condividere:** il tuo ultimo speedtest come immagine nello stile del tuo tema.

## Dispositivi
- **Grandi consumatori:** chi sta saturando la linea in questo momento? Barre delle quote, rosse con un fulmine dal 50 %, fiamme per i primi 3, icone dei dispositivi.
- **Lucchetto aperto:** se un dispositivo invia molto traffico non cifrato verso internet (HTTP, FTP, Telnet, mail senza TLS), compare un lucchetto con una spiegazione. L'app non vede alcun contenuto, solo quello che segnala il riconoscimento del traffico della UDM.

## Altro
- [Più router](IT-Multiple-Routers) in un'unica finestra, anche come router di riserva.
- [Home Assistant (MQTT) e Prometheus](IT-Integrations).
- [Temi](IT-Themes) con editor, 8 temi integrati.
- Interfaccia in 11 lingue, modalità portable, esportazione della diagnostica, **modalità risparmio energetico** a batteria.
- **Modalità demo** senza router: opzione di avvio `--demo`.
