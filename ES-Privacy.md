[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Privacidad

- Todas las mediciones se quedan en un archivo SQLite **en tu PC**. Sin cuenta, sin nube, sin telemetría.
- A internet solo salen el ping al destino configurado y la búsqueda de actualizaciones en GitHub (desactivable).
- El webhook, MQTT, Prometheus y la prueba DNS solo funcionan si los activas tú.
- La app se conecta al router solo por **HTTPS** y comprueba su certificado. Las redirecciones a otras direcciones se rechazan.
- La contraseña y la clave API se cifran con DPAPI de Windows.
- Las exportaciones de diagnóstico y de ajustes nunca contienen la contraseña, la clave API ni la dirección del webhook.
- El «candado abierto» solo evalúa lo que informa el reconocimiento de tráfico de la UDM; la app nunca ve ningún contenido.
