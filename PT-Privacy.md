[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Privacidade

- Todas as medições ficam num arquivo SQLite **no seu PC**. Sem conta, sem nuvem, sem telemetria.
- Para a internet vão apenas o ping ao destino configurado e a verificação de atualizações no GitHub (pode ser desativada).
- Webhook, MQTT, Prometheus e teste de DNS só funcionam se você mesmo os ativar.
- O app se conecta ao roteador apenas via **HTTPS** e verifica o certificado dele. Redirecionamentos para endereços de terceiros são recusados.
- Senha e chave de API são criptografadas com o DPAPI do Windows.
- As exportações de diagnóstico e de configurações nunca contêm senha, chave de API ou endereço do webhook.
- O “cadeado aberto” avalia apenas o que o reconhecimento de tráfego da UDM informa; o app nunca vê conteúdo.
