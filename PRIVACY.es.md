# CAPTADO — Privacidad

Versión 3.1 · se aplica desde CAPTADO 1.9.0

CAPTADO es obra de Aleksei Gorianskii («el autor»). Este texto explica qué pasa con tus datos cuando usas CAPTADO.

## El autor no recibe nada

CAPTADO no tiene cuentas, analítica, publicidad ni informes de errores. No envía nada al autor.

## Qué se queda en tu equipo

CAPTADO guarda en tu equipo solo:

- la configuración, incluido el idioma de la interfaz;
- el historial: rutas de los archivos que abriste, posiciones, bucles e idioma de reconocimiento de cada archivo;
- un registro de qué partes de cada archivo se han reconocido y de si su reconocimiento está activado;
- los subtítulos que importaste o creaste, y los archivos de subtítulos originales;
- las últimas carpetas usadas en los diálogos para abrir archivos;
- el registro de que diste permiso para enviar audio a un servicio de reconocimiento, y la versión del texto que aceptaste;
- un archivo de registro con mensajes técnicos, sin nombres de archivo ni rutas;
- la caché de la forma de onda (la forma del sonido de los archivos que abriste);
- la caché del texto de los subtítulos de los archivos de vídeo que abriste;
- el tamaño y la posición de la ventana;
- tu clave de API de ElevenLabs, si la introdujiste. Se guarda en el Administrador de credenciales de Windows o en el Llavero de macOS.

Puedes borrar el historial en CAPTADO. Al desinstalar CAPTADO en Windows, puedes elegir eliminar estos datos. Tu clave de API de ElevenLabs permanece en el Administrador de credenciales de Windows: elimínala en CAPTADO (Configuración → Reconocimiento de voz) antes de desinstalar, o en el propio Administrador de credenciales.

En un Mac, CAPTADO se elimina moviéndolo a la Papelera. Sus datos se conservan. Para eliminarlos, borra las carpetas `com.agorianskii.captado` en `~/Library/Application Support`, `~/Library/WebKit`, `~/Library/Caches` y `~/Library/Logs`. Antes, elimina tu clave de API de ElevenLabs en CAPTADO o en la app Acceso a Llaveros.

## Cuándo se conecta CAPTADO a internet

CAPTADO se conecta a internet solo en dos casos.

**1. Buscar actualizaciones.** CAPTADO pregunta a GitHub si hay una versión nueva al iniciarse (como máximo una vez al día) o cuando haces clic en «Buscar actualizaciones». Si aceptas, descarga la actualización de GitHub. GitHub recibe los datos técnicos habituales de una solicitud web, como tu dirección IP. Consulta la [Declaración de privacidad de GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Puedes desactivar la búsqueda automática en Configuración.

**2. Reconocimiento de voz, solo cuando lo usas.** Cuando guardas tu clave de API o abres el reconocimiento de voz, CAPTADO pregunta a ElevenLabs si la clave funciona y cuántos créditos quedan. Cuando activas el reconocimiento para un archivo, CAPTADO envía el audio de ese archivo a ElevenLabs con tu propia clave de API, entero o por partes a medida que suena, también después de volver a abrir el archivo, hasta que detengas el reconocimiento o se haya reconocido todo el archivo. Los datos van a tu propia cuenta de ElevenLabs. CAPTADO te pide permiso antes del primer envío. Envía el audio con un nombre neutro, no con el nombre real del archivo. Destinatario: Eleven Labs Inc., EE. UU., y sus empresas afiliadas. Tus datos pueden tratarse fuera de la UE. ElevenLabs los trata según sus propias condiciones y su [Política de privacidad](https://elevenlabs.io/privacy-policy). Puedes retirar el permiso en CAPTADO en cualquier momento.

## La ventana de CAPTADO

En Windows, CAPTADO muestra su ventana con Microsoft Edge WebView2, una parte de Windows. WebView2 sigue la configuración de datos de diagnóstico de tu Windows. En macOS usa WebKit, una parte de macOS.

## Cambios

Si este texto cambia, la versión nueva llega con una versión nueva de CAPTADO.

## Contacto

Preguntas: [Issues](https://github.com/AlekseyGor/captado/issues) en el repositorio oficial de CAPTADO.

Si las traducciones no coinciden, prevalece la versión en inglés.
