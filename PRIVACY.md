# CAPTADO — Privacy

Version 5.0 · applies from CAPTADO 1.12.0

CAPTADO is made by Aleksei Gorianskii ("the author"). This text explains what happens to your data when you use CAPTADO.

## The author receives nothing

CAPTADO has no accounts, no analytics, no advertising and no crash reports. It sends nothing to the author.

## What stays on your computer

CAPTADO keeps on your computer only:

- settings, including the interface language;
- History: paths to the files you opened, positions, loops and recognition language for each file;
- a record of which parts of each file were recognized, by which service, and whether recognition is on for it;
- the languages you chose for speech recognition;
- the models for speech recognition and translation that you downloaded, and which file of each model its authors publish now;
- subtitles you imported or created, and the original subtitle files;
- the folders last used in the windows for opening and saving files;
- the record that you gave permission to send audio to a recognition service, and the version of the text you accepted;
- a log file with technical messages, without file names or paths;
- the waveform cache (the shape of the sound of the files you opened);
- the cache of the subtitle text from the video files you opened;
- the size and position of the window;
- the time of the last check for updates, the version you chose to skip and the version of CAPTADO that ran last;
- on Windows, entries of the installer in the registry: CAPTADO in "Open with" and in "Default apps", and the language of the installer;
- on a Mac, the language of CAPTADO for the menus of the system;
- your ElevenLabs API key, if you entered one. It is stored in Windows Credential Manager or in the macOS Keychain.

You can clear History in CAPTADO. When you uninstall CAPTADO on Windows, you can choose to delete this data. Your ElevenLabs API key stays in Windows Credential Manager: remove it in CAPTADO (Settings → Speech recognition) before uninstalling, or in Credential Manager.

On a Mac you remove CAPTADO by moving it to the Trash. Its data stays. To delete it, delete the folders named `com.agorianskii.captado` in `~/Library/Application Support`, `~/Library/WebKit`, `~/Library/Caches` and `~/Library/Logs`, and the file `com.agorianskii.captado.plist` in `~/Library/Preferences`. Remove your ElevenLabs API key in CAPTADO before that, or in the app Keychain Access.

## When CAPTADO connects to the internet

Speech recognition with Parakeet and translation run on your computer: the audio and the text are not sent anywhere. On a Mac, translation with the service "Apple" is done by macOS on your Mac. Apple may collect information about the use of its translation: which app uses it, which pair of languages, and how fast it works. Your text and its translation are not part of that information. macOS downloads the languages for this translation from Apple when you agree in its window.

CAPTADO connects to the internet only in three cases.

**1. Checking for updates.** CAPTADO asks GitHub whether a new version exists, when it starts (at most once a day) or when you click "Check for updates". If you agree, it downloads the update from GitHub. If you have downloaded a model, CAPTADO also asks at the same check the site the model comes from, GitHub or Hugging Face, whether its file has changed; it downloads the new file only when you click "Update". These sites receive the usual technical data of a web request, such as your IP address. See the [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) and the [Hugging Face Privacy Policy](https://huggingface.co/privacy). You can turn the automatic check off in Settings.

**2. Speech recognition with ElevenLabs, only when you use it.** When you save your API key or open speech recognition with ElevenLabs, CAPTADO asks ElevenLabs whether the key works and how many credits are left. When you turn recognition with ElevenLabs on for a file, CAPTADO sends the audio of that file to ElevenLabs with your own API key, in whole or in parts as the file plays, also after you open the file again, until you stop the recognition or the whole file is recognized. The data goes to your own ElevenLabs account. CAPTADO asks for your permission before the first sending. It sends the audio under a neutral name, not the real file name. Recipient: Eleven Labs Inc., USA, and its affiliates. Your data may be processed outside the EU. ElevenLabs processes it under its own terms and [Privacy Policy](https://elevenlabs.io/privacy-policy). You can revoke the permission in CAPTADO at any time.

**3. Downloading a model, only when you click "Download" or "Update".** The speech recognition model Parakeet comes from GitHub, the translation models Gemma and Hy-MT3 come from Hugging Face. These sites and the storage services that deliver their files receive the usual technical data of a web request, such as your IP address. The privacy texts of both sites are linked in case 1.

## The window of CAPTADO

On Windows, CAPTADO shows its window with Microsoft Edge WebView2, a part of Windows. WebView2 follows the diagnostic data settings of your Windows. On macOS it uses WebKit, a part of macOS.

On a Mac, a right click on the subtitle text opens the menu of macOS. "Translate in CAPTADO" works on your computer. The other items, for example the search, "Share" and "Services", belong to macOS: they pass the selected text to other programs under the rules of macOS.

## Changes

If this text changes, the new version comes with a new version of CAPTADO.

## Contact

Questions: [Issues](https://github.com/AlekseyGor/captado/issues) in the official CAPTADO repository.

If translations differ, the English version prevails.
