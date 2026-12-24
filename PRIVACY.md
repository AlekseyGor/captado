# CAPTADO — Privacy

Version 3.1 · applies from CAPTADO 1.9.0

CAPTADO is made by Aleksei Gorianskii ("the author"). This text explains what happens to your data when you use CAPTADO.

## The author receives nothing

CAPTADO has no accounts, no analytics, no advertising and no crash reports. It sends nothing to the author.

## What stays on your computer

CAPTADO keeps on your computer only:

- settings, including the interface language;
- History: paths to the files you opened, positions, loops and recognition language for each file;
- a record of which parts of each file were recognized and whether recognition is on for it;
- subtitles you imported or created, and the original subtitle files;
- the folders last used in the open dialogs;
- the record that you gave permission to send audio to a recognition service, and the version of the text you accepted;
- a log file with technical messages, without file names or paths;
- the waveform cache (the shape of the sound of the files you opened);
- the cache of the subtitle text from the video files you opened;
- the size and position of the window;
- your ElevenLabs API key, if you entered one. It is stored in Windows Credential Manager or in the macOS Keychain.

You can clear History in CAPTADO. When you uninstall CAPTADO on Windows, you can choose to delete this data. Your ElevenLabs API key stays in Windows Credential Manager: remove it in CAPTADO (Settings → Speech recognition) before uninstalling, or in Credential Manager.

On a Mac you remove CAPTADO by moving it to the Trash. Its data stays. To delete it, delete the folders named `com.agorianskii.captado` in `~/Library/Application Support`, `~/Library/WebKit`, `~/Library/Caches` and `~/Library/Logs`. Remove your ElevenLabs API key in CAPTADO before that, or in the app Keychain Access.

## When CAPTADO connects to the internet

CAPTADO connects to the internet only in two cases.

**1. Checking for updates.** CAPTADO asks GitHub whether a new version exists, when it starts (at most once a day) or when you click "Check for updates". If you agree, it downloads the update from GitHub. GitHub receives the usual technical data of a web request, such as your IP address. See the [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). You can turn the automatic check off in Settings.

**2. Speech recognition, only when you use it.** When you save your API key or open speech recognition, CAPTADO asks ElevenLabs whether the key works and how many credits are left. When you turn recognition on for a file, CAPTADO sends the audio of that file to ElevenLabs with your own API key, in whole or in parts as the file plays, also after you open the file again, until you stop the recognition or the whole file is recognized. The data goes to your own ElevenLabs account. CAPTADO asks for your permission before the first sending. It sends the audio under a neutral name, not the real file name. Recipient: Eleven Labs Inc., USA, and its affiliates. Your data may be processed outside the EU. ElevenLabs processes it under its own terms and [Privacy Policy](https://elevenlabs.io/privacy-policy). You can revoke the permission in CAPTADO at any time.

## The window of CAPTADO

On Windows, CAPTADO shows its window with Microsoft Edge WebView2, a part of Windows. WebView2 follows the diagnostic data settings of your Windows. On macOS it uses WebKit, a part of macOS.

## Changes

If this text changes, the new version comes with a new version of CAPTADO.

## Contact

Questions: [Issues](https://github.com/AlekseyGor/captado/issues) in the official CAPTADO repository.

If translations differ, the English version prevails.
