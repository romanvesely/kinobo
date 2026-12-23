# Changelog

What came with each version of Kinobo, newest first. The program itself is in the
[releases](https://github.com/romanvesely/kinobo/releases); only the latest release is kept
there, so this file is the full history.

## 2.3.0 (2026-12-23)

- Kinobo now also runs on the **Kobo Clara Colour**. One package fits both devices.
  - Covers, pictures and text colours in books, links and highlights appear in colour, in light
    and dark mode. Highlights: yellow, orange, aqua and pink.
  - New setting Color Style with Standard and Vivid.
  - Quitting Kinobo restarts the device, because Kobo's software can only be started once per boot there.
  - Wi-Fi works if it was on in Kobo's software before Kinobo was started. Bluetooth audio does
    not work on the Clara Colour yet.
- Clara 2E: looks and works as before.

## 2.2.2 (2026-12-17)

- More reliable Wi-Fi when the device goes to sleep right after waking up: Kinobo now waits
  until the Wi-Fi driver has finished loading before switching Wi-Fi off again, and keeps the
  same pauses between the individual steps as the Kobo software. Before, opening and quickly
  closing the cover could leave the device frozen with the light on.
- Log lines about power, Wi-Fi and Bluetooth are written to storage right away, so they are
  not lost if the device has to be forced off.

## 2.2.1 (2026-12-16)

- Faster start with many books: Kinobo remembers title, author and cover of each book and
  only reads a book again when it was added or changed (with about 100 books the start was
  several seconds slower before).
- After an update, Kinobo restarts on the next wake-up only when it really needs to; new files
  for the browser engine or speech output no longer cause a restart.

## 2.2.0 (2026-12-16)

- BookOrbit sync now works in both directions:
  - Reading position: Kinobo fetches the position when you open a book and sends it when you
    close the book or the device goes to sleep (only if Wi-Fi is already on). If BookOrbit is
    further along, Kinobo asks whether to go to the last page read instead of jumping.
  - Read status: "reading", "read" and "unread" go both ways; the newer change wins. A book
    set to unread in BookOrbit leaves "Jump back in". Resetting a book in BookOrbit moves it
    back to the start on the device.
  - Reading time: Kinobo sends reading sessions, so BookOrbit's statistics (streak, reading
    rhythm, pages per month and more) fill up from reading on the device.
  - Highlights, notes and bookmarks go both ways, including deletions; highlights made in the
    BookOrbit web reader appear on the device.
  - A book deleted on the device is downloaded again on the next sync as long as it is in
    BookOrbit; to remove it for good, remove it in BookOrbit.

## 2.1.1 (2026-12-16)

- Home: a book you only opened (without turning a page) now stays at the front of "Jump back
  in" after Kinobo restarts, for example after an update. Syncing still counts only real
  reading.

## 2.1.0 (2026-12-16)

- Browser: Chinese, Japanese, Korean and Arabic now show on websites. The free Noto fonts are
  loaded together with the engine (about 57 MB more); if the engine is already installed, the
  browser start page offers to load just the fonts.
- VoiceView: a swipe now always moves to the next or previous item, wherever it starts, and
  icon buttons (close, menu, search, table of contents, back, bookmark and more) are announced
  by name.
- Library filter: "Documents" and "Samples" without items are dimmed and cannot be tapped.
- "Popular highlights" in the book menu opens its page and says when a book has none.

## 2.0.0 (2026-12-16)

- New browser engine: the browser can now use Chromium (CEF 156), so current websites look
  like they do on a phone. The first time you open the browser, Kinobo asks whether to load the
  engine; the device then downloads it once directly from the servers of the CEF project and of
  Debian (about 320 MB, a few minutes) and keeps it (about 245 MB). Until then, or if you say
  no, the browser works as before.
- The engine runs as its own program with limited rights and is closed completely when you
  leave the browser, so its memory is freed again.
- Address bar: tapping it selects the address, typing replaces it.
- Page turn animations and their row in Aa › More were removed.
- Known gap: Arabic, Chinese, Japanese and Korean characters on websites show as boxes.

## 1.10.0 (2026-12-16)

- Page turn animations (Aa › More) now work: when turned on, the new page sweeps in as a band
  of vertical strips in the direction you turn (forward from right to left, back from left to
  right). Off by default; not shown in dark mode.
- The browser is back: versions 1.8.0 and 1.9.0 were built without it by mistake.

## 1.9.0 (2026-12-16)

- Landscape: the Aa sheet now takes at most 80 % of the screen height and its content scrolls
  below the tabs, so every row is reachable with a large layout size or ADHD reading turned on.

## 1.8.0 (2026-12-16)

- Reading progress (Aa › More › Reading progress) now offers: Page in chapter, Page in book,
  Time left in chapter, Time left in book, None. Location is gone.
- Pages are screen pages: the number of page turns with your current font and layout, e.g.
  "Page 296 of 921" or "Page 10 of 17 in chapter". Page 1 is the first page of the book's main
  text; cover, title pages and table of contents have no page number.
- The total is counted in the background after a book is opened or the layout changes and
  then kept; until it is known, only the current page is shown. Go to › Page, the notebook and
  "Back to page" use the same page numbers.
- Settings: a stored "Location" choice becomes "Page in book".

## 1.7.0 (2026-12-16)

- VoiceView screen reader: Settings › Accessibility › VoiceView reads the screen aloud
  through a paired Bluetooth speaker or headphones. Tap an item to hear it, swipe to move to
  the next or previous item, double-tap to activate it. Voice volume and speed can be set.
  Without a Bluetooth audio device, turning it on opens the Bluetooth devices page.
- Speech is done on the device (SVOX Pico voices for German and English); nothing is sent
  anywhere.

## 1.6.0 (2026-12-16)

- Browser: the "Browser" quick action opens a web browser with address bar, back, forward,
  reload, bookmarks, history and browser settings (JavaScript, images, search engine, clear
  history and cookies).
- Article mode (menu › Article mode) shows the text and pictures of a page cleanly, like a
  book page; "Web mode" goes back to the full page. Modern page layouts can look simpler in
  web mode than on a desktop browser.

## 1.5.0 (2026-12-16)

- Bluetooth: turn it on in Settings › Wi-Fi & Bluetooth or in the quick actions, find and
  pair headphones and speakers, connect, disconnect or forget them. A paired device reconnects
  by itself after waking.
- Wi-Fi works like on the reference: it stays connected while the device is awake, turns off
  while asleep and reconnects on waking. Airplane mode is the only switch and also turns off
  Bluetooth. The status bar shows the real signal strength.

## 1.4.0 (2026-12-16)

- Orientation: Aa › Layout › Orientation switches the reading view between portrait and
  landscape (the device has no motion sensor, so it is chosen by hand). Your place in the book
  is kept; the choice is remembered. Library, settings and other screens stay upright.

## 1.3.0 (2026-12-16)

- My Account: connect your own BookOrbit server on the device. Settings › My Account › Sign in
  with an existing account, then server address, user name and password. Kinobo checks the
  sign-in, stores only a key derived from the password and starts syncing. "Deregister device"
  removes the account; books and reading positions stay on the device. See "Connect BookOrbit"
  in the README.
- Without an account the sync quick action is off, as on the reference.
- Settings: the scroll column only appears when a page does not fit on one screen.
- Layout size Large: the book menu leaves the status bar free, the sort sheet fits its content,
  the reading toolbar gives the title more room.

## 1.2.2 (2026-12-16)

- Settings: "Back" returns to the page you came from (for example Accessibility › Appearance ›
  Back now lands in Accessibility again).
- Device options: order as on the reference; "Quit Kinobo" moved to the end. "Rescan library"
  is gone, books are picked up automatically on start, after USB and after syncing.
- Power saver works: off skips deep sleep, so the device wakes faster but uses more battery
  while asleep.
- Layout size: Standard or Large, applied at once to the interface (book text keeps its size).
- Features the device lacks are hidden instead of greyed out: orientation lock (no motion
  sensor), animations, "Sync" without a BookOrbit account. The page is called "Wi-Fi" until
  Bluetooth arrives. Row descriptions are no longer cut off.

## 1.2.1 (2026-12-15)

- Books with page numbers: the back button reads "Back to page …" and the notebook shows
  "Page …" instead of locations (locations before the first page mark and in "Location in book").
- Tapping: links in the text react within the same distance as on the reference; tapping a
  highlight needs a direct hit.

## 1.2.0 (2026-12-15)

- Page numbers: books with a page list show their printed page numbers ("Page 509 of 511").
  For such books "Page in book" is the default reading progress; without a page list it is
  dimmed, like on the reference.
- Go to: choose page number or location; an invalid number keeps the dialog open with a message.
- Restart: before the device restarts, a "Your device is restarting." screen appears.

## 1.1.1 (2026-12-15)

- Reading: the page-flip footer shows the chapter title and a progress line such as
  "Loc 30 of 7492 | 5 min left in chapter | 0%"; the chapter arrows sit next to it.
- Reading progress: the extra mode "Page in chapter" is removed; the modes and their order
  match the reference, the default is "Location in book". A saved "Page in chapter" setting
  switches to the default.
- Empty screens (for example no collections yet) center their message; only the link is tappable.

## 1.1.0 (2026-12-15)

- Notebook: chapter headings when sorted by location; each entry starts with its location and
  type ("Loc 80 | Highlight") and has a menu with Delete; notes show "Note:" before the text.
- Reading: the arrows in the page-flip footer go to the previous and next chapter (or a nearer
  waypoint) and are dimmed when there is nowhere to go; the "Back to …" button stays.
- Dictionary card while reading: a menu with "Open dictionary" and "Change dictionary"; the
  choice is remembered per book, the default is the dictionary in the book's language.
- Collections: a Collections view, favorite collections with a star, a row of collections in the
  library, and "Add or remove content" to put several books into a collection at once. New
  settings page for collections.
- Search: the Dictionary card from 1.0.9 is removed again; the reference shows it only in the
  kids profile.

## 1.0.9 (2026-12-15)

- Search: recent searches are kept across restarts (up to six); "Clear history" empties the list.
- Search: a Dictionary card in the library search opens a list of headwords from the installed
  dictionaries; tap one to see its definition.
- Notebook: filter by highlights, notes and bookmarks; sort by location, date created or date
  modified, ascending or descending; each entry shows its date.
- Waypoints: up to three jump points per book are remembered, also after a restart, and shown as
  marks on the location slider. The back button reads "Back to …".
- Vocabulary Builder: marking a flashcard as mastered shows a notice with Undo. The header buttons
  are Sort, Flashcards, About and Close.
- Wi-Fi list: subheading, "No networks available" when nothing is found, "Other…" before "Rescan".

## 1.0.8 (2026-12-15)

- Keyboard: the English interface uses a US layout (QWERTY, "SPACE", $ and & on the number
  layer). New page Settings › Language & Keyboard › Keyboards; with two keyboards selected, a
  language key switches between them.
- Vocabulary Builder: filter (All, Learning, Mastered), sort, words by book and by language,
  word details with definition and usage, mark as mastered, delete, flashcards, About page.
- Library: filter chips are paged and never cut off.
- Reading: the "more" menu shows full entry names; the dictionary card is 45 % of the screen
  height (80 % expanded); bold strength per level matches the reference.
- Highlights are a solid gray fill, search hits a darker gray background, both without a frame.
- Settings: list text is centered vertically.

## 1.0.7 (2026-12-15)

- Collections: adding a book opens a full-screen picker with checkboxes.
- Selection: the bar above a text selection matches the reference layout.
- Storage: the storage page shows the space used by books and the free space.
- Wi-Fi: "Other…" opens a form for hidden networks (name, security, password).
- Aa menu: subpages have their own header with a back arrow.
- Paragraph spacing uses one em per level.
- German hyphenation uses the free LibreOffice patterns (LGPL 2.1 or later, license included).

## 1.0.6 (2026-12-15)

- Wi-Fi: Kinobo waits until the network is ready before an update, sync or dictionary download,
  and tries once more if the server name is not found.
- The Wi-Fi list keeps Wi-Fi on while it is open.
- Dictionary lists are sorted by the displayed language name.

## 1.0.5 (2026-12-15)

Includes 1.0.4, which was not released on its own.

- Dictionaries: download free dictionaries from [reader.dict](https://www.reader-dict.com)
  directly on the device (Library › Dictionaries). Tap a word while reading to look it up;
  the card opens to a full view.
- The USB screen follows the interface language.
- ChareInk uses the Less Weight set.

## 1.0.3 (2026-12-15)

- Opening the sleep cover wakes the device, closing it puts it to sleep.
- Many sizes, spacings and texts aligned with the reference.
- ChareInk is the default reading font; the free fonts come with Kinobo.

## 1.0.2 (2026-12-15)

- Books over USB: connect to a computer and confirm the USB screen to copy books.
- Software updates: tapping "Software updates" shows the search, a dialog with the new version,
  an install screen with a progress bar, and a restart.
- Releases are signed; Kinobo checks checksum and signature before installing.
- If a new version does not start, the previous one comes back on its own.
- More robust handling of damaged data files and renamed books.

## 1.0.1 (2026-12-15)

- The search field reads "Search Kobo".
- The library scrollbar on the right can be dragged.
- Going to sleep no longer blocks the screen; the power button cancels it right away.
- The airplane icon only shows when airplane mode is switched on.
- The charging light behaves like on the stock software.

## 1.0.0 (2026-12-15)

- First release: EPUB reader with its own typesetting engine, library with collections, search,
  dictionary lookup, front light, Wi-Fi, sleep, font choice, and updates over Wi-Fi. Starts from
  NickelMenu; quitting brings Nickel back.
