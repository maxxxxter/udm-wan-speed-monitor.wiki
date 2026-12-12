[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Troubleshooting

**Windows shows a warning on startup ("Windows protected your PC").**
The files are not signed yet. *More info → Run anyway*. You can check authenticity with `SHA256SUMS.txt` ([Installation](EN-Installation)).

**Sign-in fails.**
- The account must be **local** (no UI/cloud account) and **without two-factor authentication**.
- The **View Only** role is enough.
- Alternatively, use an **API key** (UniFi Network 9 and later), see [Setup](EN-Setup).

**"Certificate changed".**
This happens after a firmware update or when the UDM gets a new certificate. Check whether you just changed something yourself; if so, click **Yes**.
If the message appears for no obvious reason, it could also be an attack on your network – better click **No** and investigate.

**"No data".**
The UDM hasn't responded for a while (network down, UDM restarting, credentials changed). The app keeps trying and shows the values as soon as they come back.

**A line is missing.**
Check under *Settings → Display* whether it is hidden. New lines appear automatically as soon as the UDM reports them.

**Autostart doesn't work.**
Under *Settings → System*, switch "Start with Windows" off and on again once and save. In Task Manager, check under *Startup apps* that the entry is enabled.

**Speed test differs from the browser.**
The speed test runs on the UDM itself and measures the whole line; if other devices are downloading at the same time, the app subtracts their traffic.

**Reporting a problem.**
*Settings → System → Save diagnostics …* creates a file without passwords and keys. Please attach it to an
[issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues) with a short description.
