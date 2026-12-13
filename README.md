# Attention! The project has moved to a new repository; new versions will be published there. Внимание! Проект перенесен в новый репозиторий; новые версии будут публиковаться там. https://github.com/technofixte-debug/High-Hz-unlocker


High Hz Unlocker (CH version, After all, in the global version everything is the same, but without the peak_refresh_rate.

An Android app for devices running Oplus firmware (ColorOS, OxygenOS, realme UI) that keeps the screen at a high refresh rate in apps and games that the system would otherwise limit.

It has two working modes, a single main switch, a Quick Settings tile and a per-app frequency list.

Russian version: [README.ru.md](README.ru.md)

## How it works

### Standard mode (Watchdog off)

When the main switch is on, a foreground service writes the system setting `peak_refresh_rate` (`Settings.System`) in a loop:

```
1 -> 2 -> 3 -> 4 -> 5   (about 12 ms between writes, repeated every interval, 1 second by default)
```

Why a sequence and not a constant value:

- The system reacts to a change of the setting. Writing the same value again is ignored.
- After you switch to another app the system resets the refresh rate, but the stored value stays at 5. A new run of 1 to 5 changes the value again, so the system re-reads it.

Only `peak_refresh_rate` is written. `min_refresh_rate` is never touched. When the switch is turned off the loop stops and the default value is restored. This mode needs the "Modify system settings" permission.

### Watchdog mode

In this mode nothing is written to `peak_refresh_rate`. Instead the app asks the Oplus system service `oplusscreenmode` (Binder interface `com.oplus.screenmode.IOplusScreenMode`) to use a chosen refresh rate for a specific package:

```
requestGameRefreshRate(packageName, rateId)
```

- The system applies the request only while that app is on screen and keeps it until the next reboot or until it is released. The app therefore does not need to detect which app is in the foreground: no accessibility service and no usage access permission are needed.
- Rate ids: `2` = 60 Hz, `1` = 90 Hz, `3` = 120 Hz, `4` = 144 Hz, `7` = 165 Hz. Releasing a request is the same call with id `0`.
- The transaction code of the call is read by reflection from `IOplusScreenMode$Stub.TRANSACTION_requestGameRefreshRate`. If that is not possible, the code `12` is used.
- Every app in the list has its own frequency and its own on/off switch.
- After a reboot the boot receiver applies the saved state again, because the system forgets the requests when the phone restarts.

### Apps with a game mode

The game mode built into Oplus firmware (the in-game panel) can override a one-time request. To keep the chosen rate in such games the app runs a foreground service that:

- registers the selected apps in the vendor game list through the `oplusoiface` service (`registerGame`);
- sends the requests again on a timer and whenever the refresh rate of the display changes (a `DisplayManager` listener).

This part works only while the service is alive. On Oplus phones this normally requires the autostart permission for the app (Settings, Apps, the app, Autostart). Regular apps do not need the service at all, their request stays in the system.

### Main switch and tile

There is one main switch. It decides whether anything runs at all: in Standard mode it starts the 1 to 5 loop, in Watchdog mode it applies or releases the requests of the selected apps. The Quick Settings tile controls the same state and works while the app is closed.

### Refresh rate counter

An optional on-screen overlay shows the current refresh rate of the display. While the main switch is on the app keeps an overlay window on screen. In practice this helps keep the rate stable in apps with a game mode.

### App list

- Lists installed apps with search and an "enabled only" filter.
- System apps are hidden by default and can be shown with a switch.
- Games are recognised by the system game flag and by a list of well-known packages.
- The list is built in a background thread and cached in memory, so switching between sections does not reload it.

## Permissions

| Permission | Used for |
|---|---|
| Modify system settings (`WRITE_SETTINGS`) | Writing `peak_refresh_rate` in Standard mode |
| Display over other apps (`SYSTEM_ALERT_WINDOW`) | The refresh rate counter overlay |
| Query all packages (`QUERY_ALL_PACKAGES`) | Building the app list |
| Foreground service (`FOREGROUND_SERVICE`, special use) | Keeping the service alive in Standard mode and for game-mode apps |
| Receive boot completed (`RECEIVE_BOOT_COMPLETED`) | Restoring the state after a reboot |

Autostart is a vendor setting, not an Android permission. It is recommended for games.

## Requirements

- Android 10 or newer.
- Oplus-based firmware with the `oplusscreenmode` service. Without it Watchdog mode cannot work.

## Limitations

- The app uses non-public vendor interfaces through reflection. Transaction codes can differ between firmware versions, so on some phones Watchdog mode may not work. Wider compatibility is a work in progress.
- Requests made by the system's game mode can briefly override the chosen rate until the service re-applies it.
- A permanently running service and a high refresh rate increase battery use.
- A firmware update can change the vendor interfaces and break the app.

## Disclaimer

The app changes system display settings and calls internal vendor services. Use it at your own risk.
