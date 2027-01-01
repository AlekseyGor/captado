# CAPTADO — Privacidad

Versión 5.0 · se aplica desde CAPTADO 1.12.0

CAPTADO es obra de Aleksei Gorianskii («el autor»). Este texto explica qué pasa con tus datos cuando usas CAPTADO.

## El autor no recibe nada

CAPTADO no tiene cuentas, analítica, publicidad ni informes de errores. No envía nada al autor.

## Qué se queda en tu equipo

CAPTADO guarda en tu equipo solo:

- la configuración, incluido el idioma de la interfaz;
- el historial: rutas de los archivos que abriste, posiciones, bucles e idioma de reconocimiento de cada archivo;
- un registro de qué partes de cada archivo se han reconocido, con qué servicio, y de si su reconocimiento está activado;
- los idiomas que elegiste para el reconocimiento de voz;
- los modelos de reconocimiento de voz y de traducción que descargaste, y qué archivo de cada modelo publican ahora sus autores;
- los subtítulos que importaste o creaste, y los archivos de subtítulos originales;
- las últimas carpetas usadas en las ventanas para abrir y guardar archivos;
- el registro de que diste permiso para enviar audio a un servicio de reconocimiento, y la versión del texto que aceptaste;
- un archivo de registro con mensajes técnicos, sin nombres de archivo ni rutas;
- la caché de la forma de onda (la forma del sonido de los archivos que abriste);
- la caché del texto de los subtítulos de los archivos de vídeo que abriste;
- el tamaño y la posición de la ventana;
- la hora de la última búsqueda de actualizaciones, la versión que decidiste omitir y la última versión de CAPTADO que se ejecutó;
- en Windows, entradas del instalador en el registro: CAPTADO en «Abrir con» y en «Aplicaciones predeterminadas», y el idioma del instalador;
- en un Mac, el idioma de CAPTADO para los menús del sistema;
- tu clave de API de ElevenLabs, si la introdujiste. Se guarda en el Administrador de credenciales de Windows o en el Llavero de macOS.

Puedes borrar el historial en CAPTADO. Al desinstalar CAPTADO en Windows, puedes elegir eliminar estos datos. Tu clave de API de ElevenLabs permanece en el Administrador de credenciales de Windows: elimínala en CAPTADO (Configuración → Reconocimiento de voz) antes de desinstalar, o en el propio Administrador de credenciales.

En un Mac, CAPTADO se elimina moviéndolo a la Papelera. Sus datos se conservan. Para eliminarlos, borra las carpetas `com.agorianskii.captado` en `~/Library/Application Support`, `~/Library/WebKit`, `~/Library/Caches` y `~/Library/Logs`, y el archivo `com.agorianskii.captado.plist` en `~/Library/Preferences`. Antes, elimina tu clave de API de ElevenLabs en CAPTADO o en la app Acceso a Llaveros.

## Cuándo se conecta CAPTADO a internet

El reconocimiento de voz con Parakeet y la traducción funcionan en tu equipo: el audio y el texto no se envían a ninguna parte. En un Mac, la traducción con el servicio «Apple» la hace macOS en el propio Mac. Apple puede recopilar datos sobre el uso de su traducción: qué aplicación la usa, qué par de idiomas y a qué velocidad. Tu texto y la traducción no forman parte de esos datos. macOS descarga de Apple los idiomas para esta traducción cuando lo aceptas en su ventana.

CAPTADO se conecta a internet solo en tres casos.

**1. Buscar actualizaciones.** CAPTADO pregunta a GitHub si hay una versión nueva al iniciarse (como máximo una vez al día) o cuando haces clic en «Buscar actualizaciones». Si aceptas, descarga la actualización de GitHub. Si has descargado un modelo, en la misma búsqueda CAPTADO pregunta al sitio del que procede, GitHub o Hugging Face, si su archivo ha cambiado; descarga el archivo nuevo solo cuando haces clic en «Actualizar». Estos sitios reciben los datos técnicos habituales de una solicitud web, como tu dirección IP. Consulta la [Declaración de privacidad de GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) y la [Política de privacidad de Hugging Face](https://huggingface.co/privacy). Puedes desactivar la búsqueda automática en Configuración.

**2. Reconocimiento de voz con ElevenLabs, solo cuando lo usas.** Cuando guardas tu clave de API o abres el reconocimiento de voz con ElevenLabs, CAPTADO pregunta a ElevenLabs si la clave funciona y cuántos créditos quedan. Cuando activas el reconocimiento con ElevenLabs para un archivo, CAPTADO envía el audio de ese archivo a ElevenLabs con tu propia clave de API, entero o por partes a medida que suena, también después de volver a abrir el archivo, hasta que detengas el reconocimiento o se haya reconocido todo el archivo. Los datos van a tu propia cuenta de ElevenLabs. CAPTADO te pide permiso antes del primer envío. Envía el audio con un nombre neutro, no con el nombre real del archivo. Destinatario: Eleven Labs Inc., EE. UU., y sus empresas afiliadas. Tus datos pueden tratarse fuera de la UE. ElevenLabs los trata según sus propias condiciones y su [Política de privacidad](https://elevenlabs.io/privacy-policy). Puedes retirar el permiso en CAPTADO en cualquier momento.

**3. Descargar un modelo, solo cuando haces clic en «Descargar» o «Actualizar».** El modelo de reconocimiento de voz Parakeet se descarga de GitHub; los modelos de traducción Gemma y Hy-MT3, de Hugging Face. Estos sitios y los servicios de almacenamiento que entregan sus archivos reciben los datos técnicos habituales de una solicitud web, como tu dirección IP. Los textos de privacidad de ambos sitios están enlazados en el caso 1.

## La ventana de CAPTADO

En Windows, CAPTADO muestra su ventana con Microsoft Edge WebView2, una parte de Windows. WebView2 sigue la configuración de datos de diagnóstico de tu Windows. En macOS usa WebKit, una parte de macOS.

En un Mac, al hacer clic derecho en el texto de los subtítulos se abre el menú de macOS. «Traducir en CAPTADO» funciona en tu equipo. Los demás elementos, por ejemplo la búsqueda, «Compartir» y «Servicios», son de macOS: pasan el texto seleccionado a otros programas según las reglas de macOS.

## Cambios

Si este texto cambia, la versión nueva llega con una versión nueva de CAPTADO.

## Contacto

Preguntas: [Issues](https://github.com/AlekseyGor/captado/issues) en el repositorio oficial de CAPTADO.

Si las traducciones no coinciden, prevalece la versión en inglés.
