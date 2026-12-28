SNOOKER MONEY MATCH — LIVE SHARED VERSION

Upload index.html, manifest.webmanifest and sw.js to the ROOT of your GitHub Pages repository.

Firebase setup:
1. Anonymous Authentication must be enabled.
2. Open Realtime Database > Rules.
3. Replace the existing rules with the contents of database.rules.json and publish.

Sharing:
1. First phone chooses Create new match.
2. Send the complete private invitation code to the second player.
3. Second phone opens the same published app URL, pastes the code and taps Join match.
4. Both players can add, edit and delete frames; updates appear live.

Keep the invitation code private. Anyone with it can join and edit that match. Do not use public read/write rules.

The original local-file app's browser storage does not automatically transfer to the hosted version. Keep the old folder as a backup.
