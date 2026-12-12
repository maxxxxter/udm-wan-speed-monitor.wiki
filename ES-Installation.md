[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Instalación

Encontrarás todos los archivos en **[Releases → última versión](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| Archivo | Para quién | Notas |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | la mayoría | se instala solo para tu usuario, **sin permisos de administrador**, con accesos directos en el menú Inicio y el escritorio |
| `udm-wan-speed-monitor-<Version>-portable.zip` | memoria USB, sin instalación | descomprimir y ejecutar; los ajustes y el historial se guardan en la carpeta `Daten` junto al EXE |
| `udm-wan-speed-monitor-<Version>.exe` | scripts, usuarios avanzados | solo el programa, ajustes en tu perfil de usuario |
| `SHA256SUMS.txt` | todos | sumas de comprobación de todos los archivos |

## Windows SmartScreen

Los archivos todavía no tienen firma digital. Por eso, la primera vez que los ejecutes Windows puede mostrar «Windows protegió su PC».
Haz clic en **Más información** y luego en **Ejecutar de todas formas**.

## Comprobar la descarga (opcional)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

El valor tiene que coincidir con la línea de `SHA256SUMS.txt`.

## ¿Dónde está cada cosa?

| | MSI / EXE individual | Portable |
|---|---|---|
| Programa | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | carpeta descomprimida |
| Ajustes, historial, temas, registro | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | carpeta `Daten` junto al EXE |

En la carpeta de datos están `config.json` (ajustes), `history.sqlite` (historial), `themes` (tus propios temas) y `monitor.log` (registro).

## Actualizar

- **Integrado:** al iniciarse, la app consulta en GitHub si hay una versión nueva, la descarga si quieres, comprueba la suma de comprobación y se sustituye a sí misma. No se hace nada sin tu confirmación. Puedes desactivar la comprobación en los ajustes.
- **Con el MSI:** simplemente ejecuta el nuevo archivo MSI; sustituye a la versión anterior. Los ajustes, el historial y el inicio automático se conservan.

## Desinstalar

- **MSI:** *Configuración de Windows → Aplicaciones → Aplicaciones instaladas → UDM WAN Speed Monitor → Desinstalar*. La entrada de inicio automático también se elimina.
- **Portable:** borra la carpeta.
- Los ajustes y el historial se quedan en la carpeta de datos para que una reinstalación posterior los encuentre. Si quieres eliminarlo todo, borra además `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Ejecutar desde el código fuente

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # inicio normal
python -m wanmonitor --demo    # datos de ejemplo sin router
```

Opciones de inicio: `--minimized` (iniciar en la bandeja del sistema), `--demo` (datos de ejemplo), `--version`.
