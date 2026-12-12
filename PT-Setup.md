[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Configuração

O app precisa de acesso de leitura à sua UDM. Há dois caminhos.

## Caminho A: conta local somente leitura (todas as versões)

1. No UniFi, em *Settings → Admins & Users*, crie um novo admin.
2. Escolha **somente acesso local** (sem conta UI), função **View Only** (somente visualização), **sem autenticação de dois fatores**.
3. No app, em *Configurações → Conexão*, informe o IP do roteador (por exemplo `192.168.1.1`), o usuário e a senha.

## Caminho B: chave de API (UniFi Network a partir da versão 9)

1. No UniFi Network, em *Settings → Control Plane → Integrations*, gere uma chave de API.
2. No app, em *Configurações → Conexão*, escolha o login **Chave de API** e cole a chave.

## Testar e salvar a conexão

Clique em **Testar conexão**. Se der certo, clique em **Salvar**. O app detecta todas as linhas WAN (WAN 1, 2, 3 …) sozinho.

Senha e chave de API são salvas criptografadas com o DPAPI do Windows e só podem ser lidas na sua conta do Windows neste PC.

## Certificado

Na primeira conexão, o app memoriza o certificado HTTPS da UDM e passa a verificá-lo em todas as conexões.
Se ele mudar (por exemplo, depois de uma atualização de firmware), o app pergunta se você confia no novo certificado.
Veja [Solução de problemas](PT-Troubleshooting).

## Outras configurações úteis

| Página | O quê |
|---|---|
| Exibição | idioma (11 idiomas), tema, unidades, linhas visíveis, nomes próprios para cada WAN, iniciar minimizado |
| Plano e volume | velocidade contratada por linha (para “87 % de 1 Gbit/s” e a linha do plano), limite mensal, dia de cobrança |
| Notificações | download baixo demais, ping alto demais, perda de pacotes; pausa entre alertas; webhook |
| Sistema | Iniciar com o Windows (inicialização automática), verificação de atualizações, exportar/importar configurações, salvar diagnóstico |

Configurações da versão 1.x são importadas automaticamente na primeira execução. Com *Configurações → Sistema → Exportar configurações … / Importar configurações …* você pode levá-las para outro PC – sem senhas, chaves de API e endereço do webhook.
