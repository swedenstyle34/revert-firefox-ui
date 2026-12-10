# Guide: Revert Firefox Nova UI via AutoConfig

1. Place `autoconfig.js` inside `<firefox-install-dir>/defaults/pref/` (for example, `/usr/lib/firefox/defaults/pref/` or `/opt/firefox/defaults/pref/` in GNU/Linux, or `C:\Program Files\Mozilla Firefox\defaults\pref\` in Windows).
2. Place `mozilla.cfg` inside `<firefox-install-dir>/` (at the same level as the `firefox` binary, not inside `defaults`, such as `/usr/lib/firefox/` or `/opt/firefox/` in GNU/Linux, or `C:\Program Files\Mozilla Firefox\` in Windows).
3. Ensure both files use Unix (LF) line endings, start `mozilla.cfg` with a comment line (`//`), and restart Firefox completely.
