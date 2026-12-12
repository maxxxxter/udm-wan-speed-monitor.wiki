[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Funciones

## Vista en directo
- Descarga, subida y ping **por WAN**, con estado activa, reserva o sin conexión, proveedor y nombre propio.
- Gráfico de 5 minutos, 1 hora, 24 horas, 7 o 30 días, con el historial de ping debajo, incluidos pico y media.
- **Tiempo real** a través del flujo de eventos de la UDM; si se interrumpe, la app consulta los datos periódicamente.
- **Unidades a tu elección:** automático (kbit/s, Mbit/s, Gbit/s o Mbps/Gbps), fijo en Mbit/s o Gbit/s, MB/s, binario MiB/s.
- **Uso de la tarifa:** «87 % de 1 Gbit/s» y una línea de tarifa en el gráfico.

## Vistas compactas
- **Icono en la bandeja del sistema** con valores en directo.
- **Mini ventana** para fijar.
- **Indicador en la barra de tareas** junto al reloj.
- **Chincheta** en la barra de título: mantener la ventana delante o mandarla al fondo.

Si ningún router envía datos, todas las vistas muestran «sin datos» en lugar de valores antiguos.

## Cortes y alertas
- Notificación de Windows cuando: una línea se desconecta, vuelve a estar en línea, el tráfico cambia a otra línea, la UDM no es accesible.
- Alertas por descarga demasiado baja, ping demasiado alto o pérdida de paquetes durante un tiempo configurable.
- Opcionalmente por **webhook** a ntfy, Discord o Home Assistant, con botón de prueba en los ajustes.
- **Aviso cuando cambia tu IP pública**, y opcionalmente advertencia de dispositivos nuevos en la red.

## Historial y estadísticas
- Historial local en SQLite (por defecto: 30 días, ajustable hasta 365).
- Disponibilidad por mes, lista de cortes con duración, volumen de datos por día, **exportación CSV**.
- **Mapa de calor por hora del día:** ¿cuándo va lenta la línea?
- **Informe semanal** en HTML, **volumen por mes** con límite y aviso al 80 y al 100 %.

## Prueba de velocidad y calidad
- **Prueba de velocidad de la UDM** directamente desde la app.
- **Prueba de velocidad honesta:** se descuenta el tráfico de otros dispositivos; las pruebas programadas esperan a que la línea esté tranquila.
- **Nota de bufferbloat** de A+ a F en cada prueba de velocidad, **asesor** para Smart Queues con comparación antes/después.
- **Aviso de congestión en directo**, p. ej. «Subida llena (NAS Keller), ping +120 ms» o «cuello de botella en el proveedor».
- Pérdida de paquetes y jitter medidos continuamente; opcionalmente, **semáforo para videollamadas y gaming**.
- **Informe del contrato** en HTML según los criterios de la Bundesnetzagentur (la Agencia Federal de Redes de Alemania); no sustituye a la medición oficial de banda ancha.
- **Prueba DNS:** Cloudflare, Google y Quad9 comparados.
- **Tarjeta de resultado para compartir:** tu última prueba de velocidad como imagen con el aspecto de tu tema.

## Dispositivos
- **Grandes consumidores:** ¿quién está saturando la línea ahora mismo? Barras de porcentaje, en rojo con un rayo a partir del 50 %, llamas para el top 3, iconos de dispositivo.
- **Candado abierto:** si un dispositivo envía mucho tráfico sin cifrar a internet (HTTP, FTP, Telnet, correo sin TLS), aparece un candado con una explicación. La app no ve ningún contenido, solo lo que informa el reconocimiento de tráfico de la UDM.

## Otros
- [Varios routers](ES-Multiple-Routers) en una sola ventana, también como router de respaldo.
- [Home Assistant (MQTT) y Prometheus](ES-Integrations).
- [Temas](ES-Themes) con editor, 8 temas incluidos.
- Interfaz en 11 idiomas, modo portable, exportación de diagnóstico, **modo de ahorro de energía** con batería.
- **Modo demo** sin router: opción de inicio `--demo`.
