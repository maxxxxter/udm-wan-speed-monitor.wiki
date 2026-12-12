[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Recursos

## Exibição ao vivo
- Download, upload e ping **de cada WAN**, com status ativa, reserva ou offline, provedor e nome próprio.
- Gráfico de 5 minutos, 1 hora, 24 horas, 7 ou 30 dias, com o histórico de ping logo abaixo, incluindo pico e média.
- **Tempo real** pelo fluxo de eventos da UDM; se ele cair, o app passa a consultar periodicamente.
- **Unidades à escolha:** automática (kbit/s, Mbit/s, Gbit/s ou Mbps/Gbps), fixa em Mbit/s ou Gbit/s, MB/s, binária MiB/s.
- **Uso do plano:** “87 % de 1 Gbit/s” e uma linha do plano no gráfico.

## Indicadores compactos
- **Ícone na bandeja** com valores ao vivo.
- **Mini janela** para fixar na tela.
- **Indicador na barra de tarefas** logo ao lado do relógio.
- **Alfinete** na barra de título: manter a janela na frente ou mandá-la para trás.

Se nenhum roteador responder mais, todos os indicadores mostram “sem dados” em vez de valores antigos.

## Quedas e alertas
- Notificação do Windows quando: a linha fica offline, volta a ficar online, o tráfego muda para outra linha, a UDM fica inacessível.
- Alertas para download baixo demais, ping alto demais ou perda de pacotes durante um tempo configurável.
- Opcionalmente via **webhook** para ntfy, Discord ou Home Assistant, com botão de teste nas configurações.
- **Aviso de novo IP público**, e opcionalmente alerta de novos dispositivos na rede.

## Histórico e estatísticas
- Histórico local em SQLite (padrão: 30 dias, configurável até 365).
- Disponibilidade por mês, lista de quedas com duração, volume de dados por dia, **exportação CSV**.
- **Mapa de calor por hora do dia:** quando a linha fica lenta?
- **Relatório semanal** em HTML, **volume por mês** com limite e aviso em 80 e 100 %.

## Teste de velocidade e qualidade
- **Teste de velocidade da UDM** direto do app.
- **Teste de velocidade honesto:** o tráfego de outros dispositivos é descontado; testes agendados esperam a linha ficar tranquila.
- **Nota de bufferbloat** de A+ a F em cada teste de velocidade, **Consultor de bufferbloat** para Smart Queues com comparação antes e depois.
- **Aviso de congestionamento ao vivo**, por exemplo “Upload cheio (NAS Keller), ping +120 ms” ou “gargalo no provedor”.
- Perda de pacotes e jitter medidos continuamente; opcionalmente um **semáforo para videochamada e jogos**.
- **Relatório do plano** em HTML segundo os critérios da Bundesnetzagentur, a agência reguladora de telecomunicações da Alemanha (não substitui a medição oficial de banda larga).
- **Teste de DNS:** comparação entre Cloudflare, Google e Quad9.
- **Cartão de resultado para compartilhar:** o último teste de velocidade como imagem no visual do seu tema.

## Dispositivos
- **Maiores consumidores:** quem está ocupando a linha agora? Barras de participação, vermelhas com raio a partir de 50 %, chamas para o top 3, ícones de dispositivo.
- **Cadeado aberto:** se um dispositivo envia muito tráfego sem criptografia para a internet (HTTP, FTP, Telnet, e-mail sem TLS), aparece um cadeado com explicação. O app não vê conteúdo, só o que o reconhecimento de tráfego da UDM informa.

## Outros
- [Vários roteadores](PT-Multiple-Routers) numa só janela, também como router de reserva.
- [Home Assistant (MQTT) e Prometheus](PT-Integrations).
- [Temas](PT-Themes) com editor, 8 temas integrados.
- Interface em 11 idiomas, modo portátil, exportação de diagnóstico, **economia de energia** no modo bateria.
- **Modo demo** sem roteador: opção de inicialização `--demo`.
