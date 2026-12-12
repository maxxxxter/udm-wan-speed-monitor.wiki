[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Installation

All files are available under **[Releases → latest version](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| File | For whom | Notes |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | most people | installs for your user only, **no administrator rights needed**, with Start menu and desktop shortcuts |
| `udm-wan-speed-monitor-<Version>-portable.zip` | USB stick, no installation | unzip and run; settings and history are stored in the `Daten` folder next to the EXE |
| `udm-wan-speed-monitor-<Version>.exe` | scripts, advanced users | just the program, settings in your user profile |
| `SHA256SUMS.txt` | everyone | checksums of all files |

## Windows SmartScreen

The files are not digitally signed yet. That's why Windows may show "Windows protected your PC" the first time you run them.
Click **More info** and then **Run anyway**.

## Verify the download (optional)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

The value must match the line in `SHA256SUMS.txt`.

## Where is everything?

| | MSI / single EXE | Portable |
|---|---|---|
| Program | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | unzipped folder |
| Settings, history, themes, log | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | `Daten` folder next to the EXE |

The data folder contains `config.json` (settings), `history.sqlite` (history), `themes` (your own themes) and `monitor.log` (log).

## Updating

- **Built in:** On startup the app checks GitHub for a new version, downloads it if you want, verifies the checksum and replaces itself. Nothing happens without your confirmation. You can turn the check off in the settings.
- **With the MSI:** just run the new MSI file; it replaces the old version. Settings, history and autostart are kept.

## Uninstalling

- **MSI:** *Windows Settings → Apps → Installed apps → UDM WAN Speed Monitor → Uninstall*. The autostart entry is removed too.
- **Portable:** delete the folder.
- Settings and history stay in the data folder so a later reinstall can find them again. If you want to remove everything, also delete `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Running from source

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # normal start
python -m wanmonitor --demo    # sample data without a router
```

Startup options: `--minimized` (start in the system tray), `--demo` (sample data), `--version`.
