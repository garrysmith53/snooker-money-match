SNooker Money Match – update files

Included:
- index.html: updated app
- manifest.webmanifest: installable app settings
- sw.js: updated service worker cache
- icon-192.png and icon-512.png: red snooker-ball app icons

WHAT CHANGES
- Default names are Player 1 and Player 2; both remain editable.
- Pair the two phones once. Each phone remembers its pairing in that browser.
- Either phone can finish the current match and start a new one for both players.
- Completed matches are kept in Match history.
- Red snooker ball replaces the pool-ball icon.

HOW TO UPDATE GITHUB
1. Download and unzip this update.
2. Open https://github.com/garrysmith53/snooker-money-match
3. Choose Add file > Upload files.
4. Upload and replace: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
5. Commit the changes to the main branch.
6. Wait for GitHub Pages to finish deploying, then reload the app on both phones.

IMPORTANT
- Do NOT replace database.rules.json or the .github/workflows/pages.yml file.
- The existing Firebase project and published database rules are retained.
- Pair the phones once: one phone selects “Set up a shared match”; the other enters the displayed pairing code.
- Keep the pairing code private. Anyone with it can join and edit the shared match.
- Pairing is saved in each phone's browser storage. Clearing site data or changing browser/device may require pairing again.
- This version starts a new shared match room. It does not automatically import scores from an older room/version, so retain any old scores you need.
