# JEE Test Analysis Pro — Fresh Build

## Files
- `index.html` — app layout
- `style.css` — design
- `app.js` — app logic and local data storage
- `manifest.json` — installable PWA settings
- `sw.js` — offline cache

## Android / GitHub Pages setup
1. Create a new GitHub repository (Public is fine).
2. Upload all five files into the repository root. Keep the filenames exactly as shown.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the published Pages URL. Open it in Chrome on Android.
6. Use Chrome menu → **Add to Home screen** or **Install app**.
7. Open the app once while online so the service worker can cache the files.

## Data and backup
- Test records use local browser storage key `jee_analysis_pro_v1`.
- Preparation checklist and settings use separate keys.
- Use Reports & backup → Export JSON regularly. Keep the backup in Drive or another safe location.
- Importing a backup replaces current records after confirmation.

## Entry modes
- Quick entry: subject totals and correct / incorrect / unattempted counts. Defaults to 25 questions per subject.
- Question-wise: individual question records, chapter, result, time and mistake reason.
- Both: quick summary plus individual question records.

This is a fresh standalone build. It does not automatically import records from an older version; export old records first if you need to preserve them. The new build intentionally uses the same test storage key, but its backup format and app structure should be checked before importing old backups.
