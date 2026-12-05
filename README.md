# WebOS 1.2

A macOS-inspired desktop operating system that runs in a browser tab. Plain HTML, CSS and JavaScript ES modules. No frameworks, no build step needed to run, no network calls.

## Run it

- **Quick look:** open `webos-standalone.html` (one file, everything inlined). Works from a local file or any static host.
- **From source:** open `index.html` from a local web server, or from a `file://` path in Chrome, Edge or Safari. Modules load straight from `js/`.

```
python3 -m http.server 8000     # then open http://localhost:8000/
```

## What is inside

```
index.html                 shell: wallpaper, menu bar, desktop, dock, overlays
styles/                    reset, desktop, windows, dock, applications, browser, system
js/
  main.js                  boot sequence, context object, menus, session restore
  boot.js                  boot animation, login screen, lock screen
  window-manager.js        windows: drag, resize, snap, tile, cascade, z-order, animations
  system-menu.js           menu bar, dropdown menus, context menu
  desktop.js               desktop icons, marquee select, drag, rename, context menu
  dock.js                  dock, magnification, running indicators, bounce
  spotlight.js             search across apps, files, notes, settings and the web
  control-center.js        brightness, sound, dark mode, do-not-disturb, lock
  notification-center.js   notification history and badge
  shortcuts.js             global keyboard shortcuts
  file-system.js           virtual file system (folders, files, trash, search, upload/download)
  device.js                bridge to the real device (Windows drives, Android storage, launching programs)
  storage.js               IndexedDB with timeouts and a memory/localStorage fallback
  prefs.js                 settings, persisted and broadcast to the UI
  sound.js, ui.js, icons.js
  applications/            finder, browser (+ browser-engine), notes, calculator,
                           text-editor, terminal, settings, app-store, preview,
                           window-lab, extra (clock, calendar, paint, snake, activity)
assets/wallpapers/         three SVG wallpapers, inlined into the standalone build
```

## Apps

| App | What it does |
| --- | --- |
| Finder | Browse the virtual file system, grid and list views, create/rename/duplicate/delete, drag files onto folders, search, upload from your computer, download, context menus, Trash. In the desktop and Android builds it also browses real drives and real storage (see below) |
| Browser | Real iframe browsing with tabs, address bar, back/forward/reload/stop/home, bookmarks bar and star, history, downloads saved into /Downloads, `webos://` pages, blocked-site fallback |
| Notes | Notes list, search, autosave to IndexedDB |
| Calculator | Keyboard and mouse, history of the last operation |
| Text Editor | New, open, save, save as, download as .txt, font size, word wrap |
| Terminal | `help clear date ls pwd cd echo whoami history mkdir touch cat rm mv cp open` |
| Settings | Appearance, wallpaper, dock, desktop, sound, users and login, keyboard, about |
| App Store | Catalog with install/remove for the optional apps |
| Clock, Calendar, Paint, Snake, Activity Monitor | Optional apps, installed from the App Store |

## Real device access (desktop and Android builds)

The web version stays sandboxed. The Windows app and the Android APK open one extra door:

- **Windows app:** Finder gets a **This PC** section listing real drives and partitions with total and free space. Browsing a drive is read-only-safe: it lists real folders and files, opens text files in the Text Editor, and Save writes the file back to the real path. Deleting asks first and removes the real file. The App Store gets an **On this PC** section that launches programs installed on the machine (Spotify, Chrome, Edge, Notepad, Calculator, Paint, File Explorer, VS Code, Windows Terminal) through the desktop shell. If a program is not installed, WebOS says so instead of pretending.
- **Android app:** Finder gets a **This Phone** section with internal storage (and an SD card when one is mounted). Android 11+ needs **All files access** for this; WebOS shows a *Grant access* button that opens the right settings page. Browsing, opening text files and saving work the same way. The manifest declares `MANAGE_EXTERNAL_STORAGE` plus the legacy read/write permissions for older Android versions.

Everything else behaves exactly like the web version.

## Keyboard

`Alt+Space` Spotlight · `Alt+L` Launchpad · ``Alt+` `` switch windows · `Alt+W` close · `Alt+M` minimize · `Alt+Enter` maximize · `Alt+H` show desktop · `Alt+1…9` dock apps · `Alt+C` Control Center · `Alt+Shift+N` Notification Center · `Alt+Shift+L` lock · `Alt+D` dark mode · `Ctrl+Alt+←/→/↑/↓` snap · `Ctrl+S/O/N` save/open/new · Browser: `Ctrl+L/R/T/W/D`, `Alt+T/W`, `Ctrl+Tab`.

Shortcuts are Alt-based so they do not fight the host browser's own Ctrl shortcuts.

## Storage

Everything you create lives in IndexedDB in this browser profile: preferences, files, notes, browser history, bookmarks, downloads, open windows. Nothing is uploaded anywhere. If IndexedDB is unavailable, WebOS keeps running in memory and says so in Settings › About.

## Honest limits

- The **web** version has no access to your real disk: files live in the browser and leave only when you download them. Real disk access exists only in the Windows app and the Android APK, described above.
- The Windows installer was built on Linux and has not been run on a real Windows machine by the person who built it; drive listing, launching programs and saving files were tested inside the same Electron code on Linux (where the roots are `/` and the home folder).
- The Android APK is compiled, zipaligned and signature-verified but has not been installed on a real phone here. All-files access is a manual toggle the user must switch on once.
- Launching a program depends on that program existing and registering its usual command or protocol; WebOS reports when it cannot find it.
- The login password is a hash kept in this browser. It locks the screen; it is not real security.
- The Browser uses an iframe. Sites that send `X-Frame-Options` or a restrictive CSP cannot be embedded, and a page cannot read another origin's title, history or load errors. WebOS shows a fallback card with "open in a new browser tab" and never pretends to bypass that.
- Keys typed inside an embedded page go to that page, not to WebOS.
- `Ctrl+T` and `Ctrl+W` may be captured by the host browser; `Alt+T` and `Alt+W` always work.
- Battery and network indicators use whatever the browser exposes, which varies by browser.
- Tested in Chrome and Chromium (desktop and headless). Touch, Safari and Firefox have had lighter testing.

## Build the single file

```
npm i -D esbuild
node ../build.mjs        # or: node build.mjs from the folder that holds it
```

The build inlines the CSS, JS modules and wallpapers into `webos-standalone.html`.
