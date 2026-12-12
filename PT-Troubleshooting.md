[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Solução de problemas

**O Windows avisa ao iniciar (“O Windows protegeu o computador”).**
Os arquivos ainda não são assinados. *Mais informações → Executar assim mesmo*. A autenticidade você confere com `SHA256SUMS.txt` ([Instalação](PT-Installation)).

**O login falha.**
- A conta precisa ser **local** (não uma conta UI/de nuvem) e **sem autenticação de dois fatores**.
- A função **View Only** (somente visualização) basta.
- Como alternativa, use uma **chave de API** (UniFi Network a partir da 9), veja [Configuração](PT-Setup).

**“O certificado mudou”.**
Isso acontece depois de uma atualização de firmware ou de um novo certificado da UDM. Veja se você mesmo acabou de mudar algo; nesse caso, clique em **Sim**.
Se a mensagem aparecer sem motivo aparente, pode ser também um ataque na rede – então é melhor clicar em **Não** e investigar.

**“Sem dados”.**
A UDM ficou um tempo sem responder (rede caiu, UDM reiniciando, credenciais alteradas). O app continua tentando e mostra os valores assim que voltarem.

**Falta uma linha.**
Em *Configurações → Exibição*, verifique se ela está oculta. Novas linhas aparecem automaticamente assim que a UDM as informa.

**A inicialização automática não funciona.**
Em *Configurações → Sistema*, desligue e ligue de novo “Iniciar com o Windows” uma vez e salve. No Gerenciador de Tarefas, em *Aplicativos de inicialização*, confira se a entrada está habilitada.

**O teste de velocidade difere do navegador.**
O teste de velocidade roda na própria UDM e mede a linha inteira; se outros dispositivos estiverem baixando ao mesmo tempo, o app desconta o tráfego deles.

**Relatar um problema.**
*Configurações → Sistema → Salvar diagnóstico …* gera um arquivo sem senhas nem chaves. Anexe-o com uma breve descrição a uma
[issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues).
