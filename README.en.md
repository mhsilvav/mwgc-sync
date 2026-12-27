<p align="center">
  <img src="docs/img/logo.png" alt="MWGC-Sync" width="120">
</p>

<p align="center"><a href="README.md">Español</a> | <b>English</b></p>

# MWGC-Sync

Automatically syncs your MyWhoosh activities to Garmin Connect, with no need to upload each activity (.fit) by hand.

## What it does

- Detects when you finish a ride in MyWhoosh (or when you close the app) and uploads the activity to Garmin Connect.
- Avoids duplicates: if Garmin already has the activity, it is not uploaded again.
- Keeps a backup copy of every `.fit` file it processes.
- Shows a system tray icon with the current status (up to date, syncing, error, stopped) and Windows notifications when it uploads an activity.
- Starts automatically when you sign in to Windows.

This is a personal project, not affiliated with Garmin or MyWhoosh. Access to Garmin Connect is unofficial and may stop working without notice.

## Motivation

MyWhoosh does not offer a native Garmin Connect integration. This is not a technical limitation on Garmin's side: for years Garmin has provided an API that lets third-party apps (Zwift, TrainerRoad, Wahoo, etc.) upload activities directly to Garmin Connect, and many indoor cycling platforms already use it. The missing piece is on MyWhoosh's side, which so far has not built or maintained that connection.

In the meantime, MyWhoosh does let you download the `.fit` file of each activity from its website, and you can upload that file to Garmin Connect manually. It works, but it has two problems in practice:

- You have to do it one activity at a time: go to the MyWhoosh website, download the file and upload it manually.
- According to several users, manual import sometimes does not preserve all fields correctly (for example, average power or cadence).

MWGC-Sync automates that manual upload: it detects the new `.fit` file as soon as MyWhoosh finishes writing it and uploads it to Garmin Connect for you, without you having to visit any website.

## Screenshots

**System tray icon:**

![Tray icon menu](docs/img/tray-menu.png)

The program's interface is currently only in Spanish. The menu items are:

| Menu item (Spanish)             | Meaning                     |
| ------------------------------- | --------------------------- |
| Sincronizar ahora               | Sync now                    |
| Detener vigilante               | Stop the background watcher |
| Abrir respaldos (.fit)          | Open backups (.fit)         |
| Abrir registro                  | Open log                    |
| Abrir configuración             | Open settings               |
| Abrir carpeta de la aplicación  | Open application folder     |
| Acerca de...                    | About...                    |
| Quitar el ícono                 | Remove the icon             |

## Requirements

- Windows 11.
- MyWhoosh installed from the Microsoft Store (tested with version 6.2.0).
- A Garmin Connect account.

## Download and installation

1. Go to the [Releases](https://github.com/mhsilvav/mwgc-sync/releases) section and download the `.zip` of the latest version.
2. Extract it to a permanent folder, for example `C:\Programas\MWGC-Sync` (do not run it from inside the `.zip`, and do not move the folder afterwards).
3. Double-click `1-iniciar-sesion.bat` ("sign in"). It will ask for your Garmin email and password, and for the two-step verification code if you have that enabled. The password is not stored; only the session is saved, in your user folder.
4. Double-click `2-activar-inicio-automatico.bat` ("enable automatic start"). This makes the program run every time you sign in to Windows, with an icon next to the clock.

If Windows shows "Windows protected your PC" (SmartScreen), it is because the program is not digitally signed. Choose "More info" and then "Run anyway".

## Daily use

There is nothing else you need to do. Do your ride in MyWhoosh and, a few seconds after you finish it (or when you close MyWhoosh), the activity appears in Garmin Connect and Windows shows you a notification.

The icon next to the clock shows the status:

| Icon  | Meaning                                                |
| ----- | ------------------------------------------------------ |
| Green | Up to date                                             |
| Blue  | Syncing                                                |
| Red   | Error (check that your Garmin session is still active) |
| Gray  | Stopped                                                |

Right-click the icon to sync immediately, open the backup folder or the log, and see "Acerca de..." ("About...").

## Where your data is stored

Everything is stored in your user folder, in `%APPDATA%\mwgc_sync\`: the settings, the log, the Garmin session and a copy of each uploaded activity.

## Uninstalling

Double-click `desinstalar.bat` ("uninstall") and then delete the program folder. If you also want to delete your data, remove `%APPDATA%\mwgc_sync\`.

## Disclaimer

For now, this repository only distributes the executable. The source code may be published later.

Garmin, Garmin Connect and MyWhoosh are trademarks of their respective owners. This project has no official relationship with either company. Use it at your own risk.

## Author

Developed by **[Mariano Silva](https://www.linkedin.com/in/masilvav)** (Santiago, Chile).

## License

_This is a translation for convenience; see [LICENSE](LICENSE) for the original text in Spanish._

Copyright © 2026 Mariano Silva. All rights reserved.

This software is distributed only as a compiled executable, for the personal use of the author and of the people to whom he directly provides it. Redistributing it, modifying it or using it for commercial purposes is not permitted without the author's express authorization. It is provided "as is", without warranty of any kind.
