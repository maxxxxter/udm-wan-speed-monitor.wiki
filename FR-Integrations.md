[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Home Assistant, Prometheus et webhooks

Toutes les interfaces sont **désactivées** par défaut et ne fonctionnent que si tu les actives.

## Home Assistant via MQTT

*Paramètres → Partage → MQTT* : adresse du broker, port (par défaut `1883`), en option utilisateur, mot de passe et **TLS**.

- L’application s’enregistre via l’**auto-discovery** ; les capteurs apparaissent tout seuls dans Home Assistant.
- Topics : `udm_wan/state` (mesures), `udm_wan/status` (`online`/`offline`). Le préfixe `udm_wan` est modifiable.
- Les valeurs obsolètes sont signalées comme hors ligne, pas comme d’anciens chiffres.

## Prometheus / Grafana

*Paramètres → Partage → Prometheus* : point de terminaison `http://<PC>:9877/metrics` (port réglable).
Par défaut accessible uniquement depuis ce PC (`127.0.0.1`) ; si tu le souhaites, depuis tout le réseau local.

| Métrique | Signification |
|---|---|
| `udm_wan_download_bps` | débit descendant actuel en bit/s |
| `udm_wan_upload_bps` | débit montant actuel en bit/s |
| `udm_wan_latency_ms` | ping selon l’UDM en ms |
| `udm_wan_up` | 1 = en ligne, 0 = hors ligne |
| `udm_wan_active` | 1 = achemine actuellement le trafic |
| `udm_wan_period_bytes` | volume de données sur la période de facturation |

## Webhook (ntfy, Discord, Home Assistant)

*Paramètres → Notifications → Webhook (facultatif)* : saisis l’adresse et vérifie-la avec **Tester** ; la réponse du service s’affiche à côté.
Les alertes et les notifications de panne sont alors aussi envoyées à cette adresse. L’adresse du webhook n’est jamais exportée.
