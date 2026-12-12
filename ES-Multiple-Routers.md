[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Varios routers

Además del router principal, puedes añadir **hasta 4 routers adicionales**, por ejemplo casa y oficina en una sola ventana.
Las líneas de los routers adicionales aparecen como tarjetas propias. La prueba de velocidad y los grandes consumidores se refieren al router principal.

## Añadir un router

*Ajustes → Routers adicionales → Añadir*: nombre, dirección y credenciales (contraseña o clave API), igual que en el [router principal](ES-Setup).

## Rol

| Rol | Comportamiento |
|---|---|
| **En paralelo** | funciona con normalidad junto al principal; se muestran todas las líneas |
| **Router de respaldo** | queda en espera; la app te avisa cuando asume el tráfico y cuando vuelve a quedar en espera |

Con **Activar/desactivar** puedes desactivar un router temporalmente sin borrarlo.

## Identificadores fijos (desde 2.0.2)

Cada router adicional recibe un identificador fijo. A él van ligados su historial, los nombres de sus líneas, las tarifas y los límites de volumen.
Si eliminas un router, los demás lo conservan todo. Un router añadido de nuevo no hereda nada del eliminado.
Las líneas de los routers eliminados desaparecen de las estadísticas y del informe semanal.

## Valores desactualizados

Si un router no envía nada durante un rato (al menos 30 segundos o cinco veces el intervalo de consulta), la app muestra sus líneas
sin mediciones y con estado desconocido. Los números antiguos nunca se presentan como actuales, tampoco a MQTT ni a Prometheus.
