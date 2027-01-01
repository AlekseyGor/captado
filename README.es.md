# CAPTADO

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

CAPTADO es un reproductor gratuito para Windows y macOS para practicar la comprensión auditiva cuando aprendes un idioma.

- Repite cualquier frase en bucle, con una pausa entre repeticiones.
- Ralentiza el audio sin cambiar el tono.
- Controla todo con el teclado.
- Sigue los subtítulos en un panel que resalta la frase o la palabra actual.
- Abre tus propios subtítulos SRT o VTT, o crea subtítulos con reconocimiento de voz: gratis y sin internet en tu equipo, o a través de ElevenLabs con tu propia clave de API.
- Traduce una palabra o una frase de los subtítulos al inglés, ruso o español, gratis y sin internet.
- Interfaz en inglés, ruso y español.

## ⚠️ CAPTADO no tiene firma digital

CAPTADO **no está firmado** con un certificado de Microsoft o Apple. Por eso:

- **Windows SmartScreen** puede mostrar «Windows protegió tu PC». Haz clic en **Más información** → **Ejecutar de todas formas**.
- Si **Control inteligente de aplicaciones** (Smart App Control) está activado en Windows 11, Windows no permitirá ejecutar CAPTADO. Puedes esperar una versión firmada o desactivar Control inteligente de aplicaciones en Seguridad de Windows. Desactivarlo reduce la protección de tu equipo; la decisión es tuya.
- **macOS** no abre CAPTADO la primera vez. Consulta «Instalación en un Mac».

**Descarga CAPTADO solo desde la página [Releases](https://github.com/AlekseyGor/captado/releases) de este repositorio.** Las copias de otros sitios web pueden estar modificadas. Esta página es la única garantía de que tienes la versión auténtica.

Comprueba el archivo después de descargarlo. Ejecuta esto en PowerShell, en la carpeta del instalador, y compara el resultado con `SHA256SUMS.txt` de la misma versión:

```powershell
Get-FileHash .\Captado_<versión>_x64-setup.exe -Algorithm SHA256
```

En Terminal:

```
shasum -a 256 Captado_<versión>_macos.dmg
```

Después de instalarlo, CAPTADO se actualiza solo e instala únicamente actualizaciones firmadas con la clave del autor.

## Requisitos

- Windows 11, 64 bits. Puede funcionar en Windows 10, pero no está probado.
- Microsoft Edge WebView2 (incluido en Windows 11; el instalador lo descarga si falta).
- macOS 26 o posterior, Apple Silicon o Intel. El reconocimiento de voz y la traducción en el equipo no se han probado en un Mac real con Intel.
- Para el reconocimiento de voz y la traducción en el equipo: bastan 8 GB de memoria y hace falta espacio en disco para los modelos que descargas en CAPTADO: Parakeet Ultra (reconocimiento de voz), unos 470 MB, 640 MB descomprimido; Gemma (traducción, más preciso), unos 2,8 GB; Hy-MT3 (traducción, más pequeño), unos 1,3 GB. Los modelos no forman parte del instalador.

## Instalación

1. Descarga `Captado_<versión>_x64-setup.exe` desde [Releases](https://github.com/AlekseyGor/captado/releases/latest).
2. Comprueba el SHA-256 (ver arriba).
3. Ejecuta el instalador.

## Instalación en un Mac

1. Abre `Captado_<versión>_macos.dmg` y arrastra CAPTADO a Aplicaciones.
2. Abre CAPTADO y cierra el aviso.
3. **Ajustes del Sistema** → **Privacidad y seguridad** → **Abrir igualmente** (en el plazo de una hora) e introduce la contraseña del Mac.
4. Solo hace falta una vez; las actualizaciones se instalan solas.

## Actualizaciones

CAPTADO busca una versión nueva al iniciarse, como máximo una vez al día, y pregunta antes de instalarla. Puedes desactivar la búsqueda automática y buscar a mano en **Configuración**.

## Tus datos

CAPTADO no envía nada al autor. Detalles: [Privacidad](PRIVACY.es.md).

## Comentarios

Comunica problemas e ideas en [Issues](https://github.com/AlekseyGor/captado/issues).

## Licencia

Puedes usar CAPTADO gratis según el [Acuerdo de licencia](EULA.es.md). El código fuente no se publica. Componentes de terceros y sus licencias: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

CAPTADO usa FFmpeg (LGPL 2.1). Su código fuente y las opciones de compilación se adjuntan a cada [versión publicada](https://github.com/AlekseyGor/captado/releases).

© Aleksei Gorianskii
