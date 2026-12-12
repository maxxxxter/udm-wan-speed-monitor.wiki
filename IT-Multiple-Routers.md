[Panoramica](IT-Overview) · [Installazione](IT-Installation) · [Configurazione](IT-Setup) · [Funzioni](IT-Features) · [Più router](IT-Multiple-Routers) · [Home Assistant & Prometheus](IT-Integrations) · [Temi](IT-Themes) · [Risoluzione dei problemi](IT-Troubleshooting) · [Privacy](IT-Privacy)

# Più router

Oltre al router principale puoi aggiungere **fino a 4 router aggiuntivi**, ad esempio casa e ufficio in un'unica finestra.
Le linee dei router aggiuntivi compaiono come schede separate. Speedtest e grandi consumatori valgono per il router principale.

## Aggiungere un router

*Impostazioni → Router aggiuntivi → Aggiungi*: nome, indirizzo e credenziali (password o chiave API), come per il [router principale](IT-Setup).

## Ruolo

| Ruolo | Comportamento |
|---|---|
| **In parallelo** | funziona normalmente insieme agli altri, vengono mostrate tutte le linee |
| **Router di riserva** | resta in standby; l'app ti avvisa quando prende in carico il traffico e quando torna in standby |

Con **On/off** puoi disattivare temporaneamente un router senza eliminarlo.

## ID fissi (dalla 2.0.2)

Ogni router aggiuntivo riceve un ID fisso. A questo sono legati la sua cronologia, i nomi delle sue linee, i piani e i limiti di volume.
Se rimuovi un router, gli altri mantengono tutto. Un router aggiunto di nuovo non eredita nulla da quello rimosso.
Le linee dei router rimossi spariscono dalle statistiche e dal report settimanale.

## Valori non aggiornati

Se un router non invia nulla per un po' (almeno 30 secondi o cinque volte l'intervallo di interrogazione), l'app mostra le sue linee
senza misurazioni e con stato sconosciuto. I numeri vecchi non vengono mai presentati come attuali – nemmeno a MQTT o Prometheus.
