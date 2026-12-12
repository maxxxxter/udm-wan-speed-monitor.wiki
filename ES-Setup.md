[Resumen](ES-Overview) · [Instalación](ES-Installation) · [Configuración](ES-Setup) · [Funciones](ES-Features) · [Varios routers](ES-Multiple-Routers) · [Home Assistant & Prometheus](ES-Integrations) · [Temas](ES-Themes) · [Solución de problemas](ES-Troubleshooting) · [Privacidad](ES-Privacy)

# Configuración

La app necesita acceso de lectura a tu UDM. Hay dos maneras de conseguirlo.

## Opción A: cuenta local View Only (todas las versiones)

1. En UniFi, ve a *Settings → Admins & Users* (Configuración → Administradores y usuarios) y crea un nuevo administrador.
2. Elige **Restrict to Local Access Only** (solo acceso local, sin cuenta UI), rol **View Only** (solo lectura), **sin autenticación de dos factores**.
3. En la app, ve a *Ajustes → Conexión* e introduce la IP del router (p. ej. `192.168.1.1`), el usuario y la contraseña.

## Opción B: clave API (UniFi Network 9 o posterior)

1. En UniFi Network, ve a *Settings → Control Plane → Integrations* (Configuración → Control Plane → Integraciones) y genera una clave API.
2. En la app, ve a *Ajustes → Conexión*, elige **Clave API** como método de acceso y pega la clave.

## Probar y guardar la conexión

Haz clic en **Probar conexión**. Si funciona, haz clic en **Guardar**. La app detecta sola todas las líneas WAN (WAN 1, 2, 3 …).

La contraseña y la clave API se guardan cifradas con DPAPI de Windows y solo se pueden leer con tu cuenta de Windows en este PC.

## Certificado

La primera vez que se conecta, la app memoriza el certificado HTTPS de la UDM y a partir de ahí lo comprueba en cada conexión.
Si cambia (p. ej. tras una actualización de firmware), la app te pregunta si confías en el nuevo certificado.
Consulta [Solución de problemas](ES-Troubleshooting).

## Otros ajustes útiles

| Página | Qué |
|---|---|
| Visualización | idioma (11 idiomas), tema, unidades, líneas visibles, nombre propio para cada WAN, iniciar minimizada |
| Tarifa y volumen | ancho de banda contratado por línea (para «87 % de 1 Gbit/s» y la línea de tarifa), límite mensual, día de facturación |
| Notificaciones | descarga demasiado baja, ping demasiado alto, pérdida de paquetes; pausa entre alertas; webhook |
| Sistema | Iniciar con Windows (inicio automático), búsqueda de actualizaciones, exportar/importar ajustes, guardar diagnóstico |

Los ajustes de la versión 1.x se importan automáticamente en el primer inicio. Con *Ajustes → Sistema → Exportar ajustes … / Importar ajustes …* puedes pasarlos a otro PC, sin contraseñas, claves API ni dirección de webhook.
