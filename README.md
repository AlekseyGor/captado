# CAPTADO

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

CAPTADO is a free player for Windows and macOS for listening practice when you learn a language.

- Repeat any phrase in a loop, with a pause between repeats.
- Slow the audio down without changing the pitch.
- Control everything from the keyboard.
- Follow subtitles in a panel that highlights the current phrase or word.
- Open your own SRT or VTT subtitles, or create subtitles with speech recognition: free and without internet on your computer, or through ElevenLabs with your own API key.
- Translate a word or a phrase of the subtitles into English, Russian or Spanish, free and without internet.
- Interface in English, Russian and Spanish.

## ⚠️ CAPTADO has no digital signature

CAPTADO is **not signed** with a certificate of Microsoft or Apple. Because of that:

- **Windows SmartScreen** may show "Windows protected your PC". Click **More info** → **Run anyway**.
- If **Smart App Control** is turned on in Windows 11, Windows will not let CAPTADO run. You can wait for a signed version or turn Smart App Control off in Windows Security. Turning it off lowers the protection of your computer; the decision is yours.
- **macOS** does not open CAPTADO at the first start. See “Install on a Mac”.

**Download CAPTADO only from the [Releases](https://github.com/AlekseyGor/captado/releases) page of this repository.** Copies from other websites may have been modified. This page is the only guarantee that you have the genuine version.

Check the file after downloading. Run this in PowerShell in the folder with the installer and compare the result with `SHA256SUMS.txt` in the same release:

```powershell
Get-FileHash .\Captado_<version>_x64-setup.exe -Algorithm SHA256
```

In Terminal:

```
shasum -a 256 Captado_<version>_macos.dmg
```

After installation, CAPTADO updates itself and installs only updates signed with the author's key.

## Requirements

- Windows 11, 64-bit. Windows 10 may work but is not tested.
- Microsoft Edge WebView2 (part of Windows 11; the installer downloads it if it is missing).
- macOS 26 or newer, Apple Silicon or Intel. Speech recognition and translation on the computer were not tried on a real Mac with Intel.
- For speech recognition and translation on the computer: 8 GB of memory is enough, and disk space for the models you download in CAPTADO: Parakeet Ultra (speech recognition) about 470 MB, 640 MB unpacked; Gemma (translation, more accurate) about 2.8 GB; Hy-MT3 (translation, smaller) about 1.3 GB. The models are not a part of the installer.

## Install

1. Download `Captado_<version>_x64-setup.exe` from [Releases](https://github.com/AlekseyGor/captado/releases/latest).
2. Check the SHA-256 (see above).
3. Run the installer.

## Install on a Mac

1. Open `Captado_<version>_macos.dmg` and drag CAPTADO to Applications.
2. Start CAPTADO and close the warning.
3. **System Settings** → **Privacy & Security** → **Open Anyway** (within an hour), then enter the password of your Mac.
4. Do this only once; updates install by themselves.

## Updates

CAPTADO checks for a new version when it starts, at most once a day, and asks before installing. You can turn the automatic check off and check by hand in **Settings**.

## Your data

CAPTADO sends nothing to the author. Details: [Privacy](PRIVACY.md).

## Feedback

Report problems and ideas in [Issues](https://github.com/AlekseyGor/captado/issues).

## License

CAPTADO is free to use under the [End User License Agreement](EULA.md). The source code is not published. Third-party components and their licenses: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

CAPTADO uses FFmpeg (LGPL 2.1). Its source code and build options are attached to every [release](https://github.com/AlekseyGor/captado/releases).

© Aleksei Gorianskii
