# CerdieTweaks

Windows-Optimierer in Python mit Backups, Game Mode und umkehrbaren Tweaks.

## Starten

`CerdieTweaks-Setup.exe` installiert die App. Direkt aus dem Code: `code\start.bat` doppelklicken. Benötigt Windows 10/11 und Python 3.10+. pywebview wird bei Bedarf installiert.
Für Tweaks mit „Admin“ in der App auf „Als Admin neu starten“ klicken, und zwar mit demselben Windows-Konto:
Mit einem anderen Konto würden persönliche Tweaks dort landen.

Zum Weitergeben: `CerdieTweaks-Setup.exe`. Sie installiert die App für den angemeldeten Benutzer, ohne Python und ohne Adminrechte.
`code\build.bat` baut sie zusammen mit `CerdieTweaks.exe` (dieselbe Datei, der Name entscheidet). Nach Änderungen am Code neu bauen.

## Aufbau

Alles Technische liegt im Ordner `code`.

| Datei | Inhalt |
|---|---|
| `tweaks.py` | Alle Tweaks, entfernbare Apps und bekannte Spiele. Hier erweitern. |
| `engine.py` | Registry, Anwenden, Zurücksetzen, Backups |
| `system.py` | Auslastung, Einstellungen, Game Mode, Reparaturen, App-Entfernung |
| `main.py` | Fenster und Schnittstelle zur Oberfläche |
| `bios.py` | Zeigt, welche BIOS-Einstellungen aktiv sind |
| `autostart.py` | Autostart-Programme anzeigen und schalten |
| `installer.py` | Installieren und Deinstallieren |
| `ui/` | Oberfläche (HTML, CSS, JS) |
| `test_cerdie.py` | Tests: `python -m unittest` |

## Sicherheit

- Vor dem ersten Tweak und vor jeder Wiederherstellung entsteht automatisch ein Backup in `%LOCALAPPDATA%\CerdieTweaks\backups`.
- Backups enthalten die Registry-Werte der Tweaks, **keine** persönlichen Dateien, gelöschten Temp-Dateien oder entfernten Apps.
- Defender, Firewall, Updates und Speicherintegrität werden nie verändert.
- Die App sendet keine persönlichen Daten. Ist in `main.py` ein GitHub-Projekt (`REPO`) eingetragen, fragt sie beim Start dort nach der neuesten Version.
- Der Autostart-Manager löscht nichts. Er schaltet wie der Task-Manager, und beim Deinstallieren bleibt der Autostart so, wie du ihn eingestellt hast.

## Quellen

- [Microsoft: Multimedia Class Scheduler Service](https://learn.microsoft.com/en-us/windows/win32/procthread/multimedia-class-scheduler-service)
- [Microsoft: Wiederherstellungspunkte](https://learn.microsoft.com/en-us/windows/win32/sr/calling-srsetrestorepoint)
- [WinUtil: Telemetrie](https://winutil.christitus.com/dev/tweaks/essential-tweaks/tele)
- [Win11Debloat](https://github.com/Raphire/Win11Debloat)
- [GamingPCSetup: Netzwerk-Analyse](https://djdallmann.github.io/GamingPCSetup/CONTENT/RESEARCH/NETWORK)
- [TechRadar: Microsofts Gaming-Empfehlungen](https://www.techradar.com/news/are-you-a-gamer-running-windows-11-heres-microsofts-advice-to-speed-up-games)
- [Microsoft: Datenschutz-Einstellungen](https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services)
- [PDQ: Empfehlungen im Startmenü](https://www.pdq.com/blog/how-to-disable-ads-on-windows/)
- [Winaero: Sperrbildschirm](https://winaero.com/how-to-disable-ads-in-windows-11)
- [TheWindowsClub: Hinweise im Explorer](https://thewindowsclub.com/enable-or-disable-sync-provider-notification-in-window)
- [MajorGeeks: „Einrichtung abschließen“](https://www.majorgeeks.com/content/page/disable_the_lets_finish_setting_up_your_device_reminder_for_good.html)
- [ElevenForum: Anschlagverzögerung](https://www.elevenforum.com/t/enable-or-disable-keyboard-shortcut-for-filter-keys-in-windows-11.50888/)
- [NinjaOne: Remoteunterstützung](https://www.ninjaone.com/blog/enable-or-disable-remote-assistance-connections/)
- [Win11Debloat: Vorschläge und Werbung](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Windows_Suggestions.reg)
- [Winhance: Absenken der Lautstärke](https://winhance.net/docs/features/optimizations/sound.html)
- [ElevenForum: Game Bar per Controller](https://www.elevenforum.com/t/enable-or-disable-open-game-bar-using-xbox-button-on-controller-in-windows-11.4290/latest)
- [ElevenForum: Andock-Menü](https://www.elevenforum.com/t/enable-or-disable-snap-layouts-for-maximize-button-in-windows-11.61/latest)
- [Pureinfotech: Explorer-Startseite](https://pureinfotech.com/open-file-explorer-this-pc-instead-quick-access-windows-11)
- [Windows Central: Hintergrundbild-Qualität](https://www.windowscentral.com/how-disable-image-compression-desktop-wallpapers-windows-10)
- [Winaero: Such-Highlights](https://winaero.com/how-to-disable-search-highlights-in-windows-11-and-windows-10)
- [WinUtil: Fortsetzen vom Handy](https://winutil.christitus.com/dev/tweaks/customize-preferences/disablecrossdeviceresume)
- [Microsoft: Edge-Empfehlungen](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/showrecommendationsenabled)
- [GeekRewind: Automatische Wiedergabe](https://geekrewind.com/how-to-turn-autoplay-on-or-off-in-windows-11/)
- [Microsoft: Richtlinien für Windows-KI](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai), [Editor](https://learn.microsoft.com/en-us/windows/client-management/manage-notepad), [Zwischenablage](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy), [Diagnosedaten](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system), [Online-Tipps](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-settings), [Geräte-Apps](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-deviceinstallation), [Startmeldungen](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-logon)
- [Microsoft: Edge-Richtlinien](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies)
- [Microsoft: IPv4 bevorzugen](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/configure-ipv6-in-windows)
- [Microsoft: Absturzberichte](https://learn.microsoft.com/en-us/windows/win32/wer/wer-settings)
- [Win11Debloat: Registry-Dateien](https://github.com/Raphire/Win11Debloat/tree/master/Regfiles), [WinUtil: Tweaks](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json)
- [ElevenForum: Cloud-Suche](https://www.elevenforum.com/t/enable-or-disable-cloud-content-search-for-accounts-in-windows-11.5378/latest), [Suchverlauf](https://www.elevenforum.com/t/enable-or-disable-recent-search-history-in-windows-11.5395), [Office-Dateien](https://www.elevenforum.com/t/enable-or-disable-show-files-from-office-com-in-file-explorer-home-in-windows-11.6886/), [Benachrichtigungston](https://www.elevenforum.com/t/turn-on-or-off-notification-sounds-in-windows-11.3534/post-69557), [Sprachausgabe](https://www.elevenforum.com/t/enable-or-disable-narrator-keyboard-shortcut-in-windows-11.6651)
