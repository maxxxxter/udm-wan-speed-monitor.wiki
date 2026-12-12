[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Privacy

- All readings stay in a SQLite file **on your PC**. No account, no cloud, no telemetry.
- The only things that go to the internet are the ping to the configured target and the update check on GitHub (can be turned off).
- Webhook, MQTT, Prometheus and DNS check only run if you turn them on yourself.
- The app connects to the router only via **HTTPS** and checks its certificate. Redirects to other addresses are rejected.
- Password and API key are encrypted with Windows DPAPI.
- Diagnostics and settings exports never contain the password, API key or webhook address.
- The "open padlock" only evaluates what the UDM's traffic identification reports; the app never sees any content.
