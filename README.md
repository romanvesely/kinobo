# Kinobo

A reader for the **Kobo Clara 2E** and the **Kobo Clara Colour**. Kinobo runs next to Kobo's
own software: you start it from NickelMenu, and when you quit it, Nickel comes back. It has its own typesetting engine
for EPUB, a library with collections, search, dictionary lookup, front light and Wi-Fi
handling, sleep, and reads in the font you pick.

Kinobo is distributed as a finished program in the
[releases](https://github.com/romanvesely/kinobo/releases). This repository holds the
documentation, the project page and the free fonts that go with it.

| Home | Library | Reading |
|---|---|---|
| ![Home](docs/screenshots/01-home.png) | ![Library](docs/screenshots/02-library.png) | ![Reading](docs/screenshots/03-reading.png) |

| Font menu | Settings | USB mode |
|---|---|---|
| ![Font menu](docs/screenshots/04-font-menu.png) | ![Settings](docs/screenshots/05-settings.png) | ![USB mode](docs/screenshots/06-usb-mode.png) |

The screenshots are made on a PC with public-domain books and show the English interface.

What came with each version: [CHANGELOG.md](CHANGELOG.md).

## Install

1. Install [NickelMenu](https://pgaskin.net/NickelMenu/).
2. Download `KoboRoot.tgz` from the [latest release](https://github.com/romanvesely/kinobo/releases/latest),
   copy it to `KOBOeReader/.kobo/`, eject, and let the Kobo restart.
   It installs Kinobo with its free fonts to `/mnt/onboard/.adds/kinobo/` and adds a menu entry "Kinobo".
3. Start Kinobo from NickelMenu.

One package fits both devices; Kinobo recognises the device when it starts.

### On the Clara Colour

- Tested with Kobo software 4.45.23655.
- Quitting Kinobo restarts the device; after that Kobo's own software is running.
- Kinobo can use Wi-Fi only if it was on in Kobo's software before you started Kinobo. Leave it
  switched on there. If Wi-Fi shows as not available, quit Kinobo, turn Wi-Fi on and start Kinobo again.
- Turn Bluetooth off before you start Kinobo. Bluetooth audio does not work on this device yet.

## Language

Kinobo comes in German and English. To switch, tap Settings › Device options ›
Languages and keyboard › Language, pick the language and tap Save; the Kobo restarts.

## Dictionaries

Kinobo looks up words in the free dictionaries of [reader.dict](https://www.reader-dict.com/),
made from Wiktionary (CC BY-SA 4.0). To get one, tap Library › Dictionaries and tap a language;
Kinobo downloads it directly from reader.dict and switches Wi-Fi on for it. A book uses the
dictionary of its language.

## Updates over Wi-Fi

Kinobo checks the latest release of this repository at start and at most every 24 hours
after waking up. If the release is newer, it downloads the package, verifies its checksum
and its signature (the public key is built into Kinobo), and switches to the new version
the next time the device wakes up. To do it right away, tap Settings › Device options ›
Software updates, confirm, and an install screen with a progress bar appears; Kinobo restarts
when it is done. The previous program is kept and comes back on its own if the new one never
shows its window.

Wi-Fi is only switched on when needed (update check) and off again right after. In airplane
mode it stays off.

## Books over USB

1. Connect the Kobo to your computer with the USB cable while Kinobo runs.
   Kinobo shows the "USB Drive Mode" screen and your computer sees the Kobo as a drive.
2. Copy your EPUB files to the drive.
3. Tap "Disconnect" (or pull the cable). Kinobo starts again and reads the new books.

You can also read the folder again at any time: Settings › Device options › Rescan library.

## Connect BookOrbit (optional)

If you run your own BookOrbit server, books from your library land on the device automatically,
and your reading position is synced in both directions.

1. In BookOrbit (web interface, section KOReader), create a KOReader sync user with a password.
2. On the device (Kinobo 1.3.0 or later): Settings › My Account › Sign in with an existing account.
   Enter the server address (e.g. `https://books.example.org`), the user name and the password.
   Kinobo switches Wi-Fi on for the check, stores only a key derived from the password, and then syncs.
3. To sign out: Settings › My Account › Deregister device. Books and reading positions stay on the device.

Without typing on the device, put a file `bookorbit.env` in `KOBOeReader/.adds/kinobo/` over USB:

```
ORBIT_URL=https://books.example.org/api/v1
ORBIT_USER=your-koreader-user
ORBIT_KEY=<MD5 of the password>
```

## Fonts

By default Kinobo reads in **ChareInk**, a free font for e-ink screens (Charis SIL with a
narrower line height). The interface uses Atkinson Hyperlegible Next;
OpenDyslexic is there for readers who prefer it. All three are free software under the
SIL Open Font License (see `fonts/README.md`). They come with Kinobo and are also in
`fonts/` of this repository.

Kinobo uses every font in the device's `fonts` folder and lists it in the Aa menu. To use
other fonts, put the font files in `KOBOeReader/.adds/kinobo/fonts/`.

## License

The fonts in `fonts/` have their own licenses (SIL Open Font License 1.1,
texts next to the files).

Kinobo is not affiliated with, endorsed or sponsored by Kobo (Rakuten Kobo).
Kobo is a trademark of Rakuten Kobo.
