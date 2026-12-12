[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Home Assistant, Prometheus e webhooks

Todas as integrações vêm **desligadas** de fábrica e só funcionam se você as ativar.

## Home Assistant via MQTT

*Configurações → Compartilhamento → MQTT*: endereço do broker, porta (padrão `1883`), opcionalmente usuário, senha e **TLS**.

- O app se registra via **auto-discovery**; os sensores aparecem sozinhos no Home Assistant.
- Tópicos: `udm_wan/state` (medições), `udm_wan/status` (`online`/`offline`). O prefixo `udm_wan` é configurável.
- Valores desatualizados são informados como offline, não como números antigos.

## Prometheus / Grafana

*Configurações → Compartilhamento → Prometheus*: endpoint `http://<PC>:9877/metrics` (porta configurável).
Por padrão, acessível só a partir deste PC (`127.0.0.1`); se quiser, em toda a rede local.

| Métrica | Significado |
|---|---|
| `udm_wan_download_bps` | download atual em bit/s |
| `udm_wan_upload_bps` | upload atual em bit/s |
| `udm_wan_latency_ms` | ping segundo a UDM, em ms |
| `udm_wan_up` | 1 = online, 0 = offline |
| `udm_wan_active` | 1 = está levando o tráfego agora |
| `udm_wan_period_bytes` | volume de dados no ciclo de cobrança |

## Webhook (ntfy, Discord, Home Assistant)

*Configurações → Notificações → Webhook (opcional)*: informe o endereço e verifique com **Testar**; a resposta do serviço aparece ao lado.
Alertas e avisos de queda passam a ir também para esse endereço. O endereço do webhook nunca é exportado.
