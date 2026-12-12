[Overview](EN-Overview) · [Installation](EN-Installation) · [Setup](EN-Setup) · [Features](EN-Features) · [Multiple routers](EN-Multiple-Routers) · [Home Assistant & Prometheus](EN-Integrations) · [Themes](EN-Themes) · [Troubleshooting](EN-Troubleshooting) · [Privacy](EN-Privacy)

# Features

## Live view
- Download, upload and ping **per WAN**, with status active, standby or offline, provider and your own name.
- Graph over 5 minutes, 1 hour, 24 hours, 7 or 30 days, with the ping history below it showing peak and average.
- **Real time** via the UDM's event stream; if that drops out, the app polls at regular intervals.
- **Units of your choice:** automatic (kbit/s, Mbit/s, Gbit/s or Mbps/Gbps), fixed Mbit/s or Gbit/s, MB/s, binary MiB/s.
- **Plan usage:** "87 % of 1 Gbit/s" and a plan line in the graph.

## Compact views
- **Tray icon** with live values.
- **Mini window** you can pin.
- **Taskbar display** right next to the clock.
- **Pin** in the title bar: keep the window on top or send it to the back.

If no router is reporting anymore, all views show "no data" instead of old values.

## Outages and alerts
- Windows notification when: a line goes offline, comes back online, traffic switches to another line, the UDM is unreachable.
- Alerts for download too low, ping too high or packet loss over an adjustable period.
- Optionally via **webhook** to ntfy, Discord or Home Assistant, with a test button in the settings.
- **Notice when your public IP changes**, optional warning about new devices on the network.

## History and statistics
- Local history in SQLite (default: 30 days, adjustable up to 365).
- Availability per month, outage list with duration, data volume per day, **CSV export**.
- **Heatmap by time of day:** when is the line slow?
- **Weekly report** as HTML, **volume per month** with limit and warnings at 80 and 100 %.

## Speed test and quality
- **The UDM's speed test** right from the app.
- **Honest speed test:** traffic from other devices is subtracted; scheduled tests wait for a quiet line.
- **Bufferbloat grade** from A+ to F with every speed test, **advisor** for Smart Queues with a before/after comparison.
- **Live congestion warning**, e.g. "Upload full (NAS Keller), ping +120 ms" or "bottleneck at the provider".
- Packet loss and jitter measured continuously; optional **traffic light for video calls and gaming**.
- **Plan report** as HTML based on the criteria of the Bundesnetzagentur (the German Federal Network Agency) – it does not replace the official broadband measurement.
- **DNS check:** Cloudflare, Google and Quad9 compared.
- **Shareable result card:** your latest speed test as an image in the look of your theme.

## Devices
- **Top consumers:** who is maxing out the line right now? Share bars, red with a lightning bolt from 50 %, flames for the top 3, device icons.
- **Open padlock:** if a device sends a lot of unencrypted traffic to the internet (HTTP, FTP, Telnet, mail without TLS), a padlock appears with an explanation. The app never sees any content, only what the UDM's traffic identification reports.

## Other
- [Multiple routers](EN-Multiple-Routers) in one window, also as a failover router.
- [Home Assistant (MQTT) and Prometheus](EN-Integrations).
- [Themes](EN-Themes) with an editor, 8 built-in themes.
- Interface in 11 languages, portable mode, diagnostics export, **power saving mode** on battery.
- **Demo mode** without a router: startup option `--demo`.
