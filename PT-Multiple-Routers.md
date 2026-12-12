[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Vários roteadores

Além do roteador principal, você pode incluir **até 4 roteadores adicionais**, por exemplo casa e escritório numa só janela.
As linhas dos roteadores adicionais aparecem como cartões próprios. Teste de velocidade e maiores consumidores valem para o roteador principal.

## Adicionar roteador

*Configurações → Roteadores adicionais → Adicionar*: nome, endereço e credenciais (senha ou chave de API), como no [roteador principal](PT-Setup).

## Função

| Função | Comportamento |
|---|---|
| **Em paralelo** | funciona normalmente junto, todas as linhas são exibidas |
| **Router de reserva** | fica em espera; o app avisa quando ele assume o tráfego e quando volta para a espera |

Com **Ligar/desligar** você desativa um roteador temporariamente sem excluí-lo.

## Identificadores fixos (a partir da 2.0.2)

Cada roteador adicional recebe um identificador fixo. A ele ficam ligados o histórico, os nomes das linhas, os planos e os limites de volume.
Se você remover um roteador, os outros mantêm tudo. Um roteador recém-adicionado não herda nada do removido.
Linhas de roteadores removidos somem das estatísticas e do relatório semanal.

## Valores desatualizados

Se um roteador ficar um tempo sem responder (pelo menos 30 segundos ou cinco vezes o intervalo de consulta), o app mostra as linhas dele
sem medições e com estado desconhecido. Números antigos nunca são apresentados como atuais – nem para o MQTT ou o Prometheus.
