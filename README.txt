RONIN 2027 — QUEST SYSTEM UPDATE

Files:
- index.html: main app
- icon.svg: app icon
- manifest.webmanifest: install metadata
- sw.js: offline cache and update version

Deploy:
1. Extract this ZIP.
2. Upload all four files to the root of your existing GitHub Pages repository, replacing the old index.html and adding/updating the other files.
3. Commit the changes.
4. Open the site and refresh. If the old version remains, close the installed PWA and clear the site's cached data, then reopen.

Data:
- The app continues using the existing localStorage key `ronin_detailed`.
- Existing habits, training, finance, goals, journal, missions and XP data are preserved when the browser has the old app data.
- Use Backup before deployment as a precaution. Restore accepts a RONIN JSON backup.
- Data remains local to each browser/device; this update does not add cloud sync.

Quest system:
- Status: editable character identity, rank, level, XP and six stats.
- Quests: four daily quests and a weekly training challenge tracker.
- Existing tabs and tools remain available.
