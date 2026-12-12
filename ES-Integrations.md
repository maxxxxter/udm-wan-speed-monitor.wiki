[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Home Assistant, Prometheus y webhooks

Todas las interfaces vienen **desactivadas** de fábrica y solo funcionan si tú las activas.

## Home Assistant por MQTT

*Ajustes → Compartir → MQTT*: dirección del broker, puerto (por defecto `1883`), opcionalmente usuario, contraseña y **TLS**.

- La app se registra mediante **auto-discovery**; los sensores aparecen solos en Home Assistant.
- Topics: `udm_wan/state` (mediciones), `udm_wan/status` (`online`/`offline`). El prefijo `udm_wan` se puede cambiar.
- Los valores desactualizados se notifican como offline, no como números antiguos.

## Prometheus / Grafana

*Ajustes → Compartir → Prometheus*: endpoint `http://<PC>:9877/metrics` (puerto configurable).
Por defecto solo es accesible desde este PC (`127.0.0.1`); si quieres, desde toda la LAN.

| Métrica | Significado |
|---|---|
| `udm_wan_download_bps` | descarga actual en bit/s |
| `udm_wan_upload_bps` | subida actual en bit/s |
| `udm_wan_latency_ms` | ping según la UDM en ms |
| `udm_wan_up` | 1 = en línea, 0 = sin conexión |
| `udm_wan_active` | 1 = lleva el tráfico en este momento |
| `udm_wan_period_bytes` | volumen de datos en el periodo de facturación |

## Webhook (ntfy, Discord, Home Assistant)

*Ajustes → Notificaciones → Webhook (opcional)*: introduce la dirección y compruébala con **Probar**; la respuesta del servicio aparece al lado.
A partir de ahí, las alertas y los avisos de corte se envían también a esa dirección. La dirección del webhook nunca se exporta.
