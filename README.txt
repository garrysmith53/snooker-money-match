Snooker Money Match – frame detail update

Changes:
- Tap a completed match in Match history to expand it and see every frame's scores and breaks.
- Best breaks are entered for each player on every frame.
- The match best-break totals are calculated automatically from the frame entries.
- Edit a frame to update either score or either player's break.
- Frame break information is included in copied match summaries.
- Existing pairing, live sync, new-match/history, Firebase project and security rules remain unchanged.

Update GitHub:
1. Extract this ZIP.
2. In the repository choose Add file > Upload files.
3. Replace index.html and sw.js only.
4. Commit to main and wait for GitHub Pages deployment.
5. Refresh the app on both phones.

Do not replace database.rules.json or .github/workflows/pages.yml.
Older matches created before per-frame break entry will continue to show their saved match best-break totals; their historic per-frame breaks were not recorded and cannot be reconstructed.
