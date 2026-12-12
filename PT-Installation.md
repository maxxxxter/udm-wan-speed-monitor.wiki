[Visão geral](PT-Overview) · [Instalação](PT-Installation) · [Configuração](PT-Setup) · [Recursos](PT-Features) · [Vários roteadores](PT-Multiple-Routers) · [Home Assistant e Prometheus](PT-Integrations) · [Temas](PT-Themes) · [Solução de problemas](PT-Troubleshooting) · [Privacidade](PT-Privacy)

# Instalação

Todos os arquivos estão em **[Releases → versão mais recente](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| Arquivo | Para quem | Observações |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | a maioria | instala só para o seu usuário, **sem direitos de administrador**, com atalho no menu Iniciar e na área de trabalho |
| `udm-wan-speed-monitor-<Version>-portable.zip` | pen drive, sem instalação | extraia e execute; configurações e histórico ficam na pasta `Daten` ao lado do EXE |
| `udm-wan-speed-monitor-<Version>.exe` | scripts, usuários avançados | só o programa, configurações no perfil do usuário |
| `SHA256SUMS.txt` | todos | somas de verificação de todos os arquivos |

## Windows SmartScreen

Os arquivos ainda não têm assinatura digital. Por isso, na primeira execução o Windows pode mostrar “O Windows protegeu o computador”.
Clique em **Mais informações** e depois em **Executar assim mesmo**.

## Verificar o download (opcional)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

O valor precisa ser igual à linha correspondente em `SHA256SUMS.txt`.

## Onde fica cada coisa?

| | MSI / EXE avulso | Portátil |
|---|---|---|
| Programa | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | pasta extraída |
| Configurações, histórico, temas, log | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | pasta `Daten` ao lado do EXE |

Na pasta de dados ficam `config.json` (configurações), `history.sqlite` (histórico), `themes` (temas próprios) e `monitor.log` (log).

## Atualizar

- **Integrado:** ao iniciar, o app verifica no GitHub se há uma nova versão, baixa se você quiser, confere a soma de verificação e se substitui sozinho. Nada acontece sem a sua confirmação. A verificação pode ser desativada nas configurações.
- **Com o MSI:** basta executar o novo arquivo MSI, que substitui a versão antiga. Configurações, histórico e inicialização automática são mantidos.

## Desinstalar

- **MSI:** *Configurações do Windows → Aplicativos → Aplicativos instalados → UDM WAN Speed Monitor → Desinstalar*. A entrada de inicialização automática também é removida.
- **Portátil:** apague a pasta.
- Configurações e histórico continuam na pasta de dados, para que uma reinstalação futura os encontre. Se quiser remover tudo, apague também `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Executar a partir do código-fonte

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # iniciar normalmente
python -m wanmonitor --demo    # dados de exemplo sem roteador
```

Opções de inicialização: `--minimized` (iniciar na bandeja do sistema), `--demo` (dados de exemplo), `--version`.
