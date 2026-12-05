# WebOS

A macOS-inspired desktop operating system that runs in a browser tab. Plain HTML, CSS and JavaScript. No frameworks, no build step, no network calls.

Live: https://ehabtarek662.github.io/webos/

Open the live link and you get a boot animation, a sign-in screen, and a desktop with a menu bar and a dock. Apps: Finder, Browser, Notes, Calculator, Text Editor, Terminal, Settings, App Store, plus optional Clock, Calendar, Paint, Snake and Activity Monitor.

Files you create live in IndexedDB inside your browser. Nothing is uploaded anywhere.

Keyboard: Alt+Space Spotlight, Alt+L Launchpad, Alt+C Control Center, Alt+Shift+N Notification Center, Alt+Shift+L lock screen, Ctrl+Alt+arrows snap windows, Alt+` switch windows. Settings > Keyboard lists them all.

Honest notes:

- The Browser runs sites in an iframe, so sites that forbid embedding show a fallback card with "open in a new browser tab" instead of loading. It never pretends to bypass that.
- The login password is a local hash that locks the screen. It is not real security.
- Tested in Chrome and Chromium.

`index.html` in this repository is the single-file build of the app, with all CSS, JavaScript and wallpapers inlined. The modular source (index.html plus js/, styles/ and assets/) is delivered separately as a zip.
