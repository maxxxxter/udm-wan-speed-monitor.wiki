[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Solución de problemas

**Windows muestra un aviso al iniciar («Windows protegió su PC»).**
Los archivos todavía no están firmados. *Más información → Ejecutar de todas formas*. Puedes comprobar la autenticidad con `SHA256SUMS.txt` ([Instalación](ES-Installation)).

**Falla el inicio de sesión.**
- La cuenta tiene que ser **local** (no una cuenta UI/en la nube) y **sin autenticación de dos factores**.
- Basta con el rol **View Only** (solo lectura).
- Como alternativa, usa una **clave API** (UniFi Network 9 o posterior), consulta [Configuración](ES-Setup).

**«El certificado ha cambiado».**
Ocurre tras una actualización de firmware o cuando la UDM tiene un certificado nuevo. Comprueba si acabas de cambiar algo tú; en ese caso, **Sí**.
Si el mensaje aparece sin motivo aparente, también podría tratarse de un ataque en la red: mejor **No** y revisarlo.

**«Sin datos».**
La UDM lleva un rato sin responder (red caída, la UDM se está reiniciando, credenciales cambiadas). La app sigue intentándolo y muestra los valores en cuanto vuelven a llegar.

**Falta una línea.**
Comprueba en *Ajustes → Visualización* si está oculta. Las líneas nuevas aparecen automáticamente en cuanto la UDM las notifica.

**El inicio automático no funciona.**
En *Ajustes → Sistema*, desactiva y vuelve a activar una vez «Iniciar con Windows» y guarda. En el Administrador de tareas, comprueba en *Aplicaciones de arranque* que la entrada está habilitada.

**La prueba de velocidad no coincide con la del navegador.**
La prueba de velocidad se ejecuta en la propia UDM y mide la línea completa; si otros dispositivos están descargando a la vez, la app descuenta su tráfico.

**Informar de un problema.**
*Ajustes → Sistema → Guardar diagnóstico …* genera un archivo sin contraseñas ni claves. Adjúntalo con una breve descripción en un
[issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues).
