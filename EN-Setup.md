[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Setup

The app needs read access to your UDM. There are two ways to set this up.

## Option A: local View Only account (all versions)

1. In UniFi, go to *Settings → Admins & Users* and create a new admin.
2. Choose **Restrict to Local Access Only** (no UI account), role **View Only**, **without two-factor authentication**.
3. In the app, go to *Settings → Connection* and enter the router IP (e.g. `192.168.1.1`), username and password.

## Option B: API key (UniFi Network 9 and later)

1. In UniFi Network, go to *Settings → Control Plane → Integrations* and create an API key.
2. In the app, go to *Settings → Connection*, choose **API key** as the sign-in method and paste the key.

## Test and save the connection

Click **Test connection**. If it works, click **Save**. The app detects all WAN lines (WAN 1, 2, 3 …) on its own.

Password and API key are stored encrypted with Windows DPAPI and can only be read under your Windows account on this PC.

## Certificate

The first time it connects, the app remembers the UDM's HTTPS certificate and checks it on every connection after that.
If it changes (e.g. after a firmware update), the app asks whether you trust the new certificate.
See [Troubleshooting](EN-Troubleshooting).

## Other useful settings

| Page | What |
|---|---|
| Display | language (11 languages), theme, units, visible lines, your own name for each WAN, start minimized |
| Plan and volume | booked bandwidth per line (for "87 % of 1 Gbit/s" and the plan line), monthly limit, billing day |
| Notifications | download too low, ping too high, packet loss; pause between alerts; webhook |
| System | Start with Windows (autostart), update check, export/import settings, save diagnostics |

Settings from version 1.x are imported automatically on first start. With *Settings → System → Export settings … / Import settings …* you can move them to another PC – without passwords, API keys and webhook address.
