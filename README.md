# LiftLog — iPhone web app

## What is included
- Six sections: Workouts, Routines, Progress, Muscles, Records, Profile
- Individual set logging (weight + reps), add/remove sets, previous-session reference
- Custom routines and exercise library with muscle-group mapping
- Exercise history, weight progression chart, estimated 1RM and session volume
- Muscle-group set-credit estimates (direct sets + configurable partial secondary-muscle credit)
- Muscle inactivity flags, personal best load×reps records
- Local browser storage, JSON export/import backup
- Installable PWA support (manifest + service worker)

## Important limitations in this prototype
- Data stays in the browser on this device; there is no account, cloud sync, or automatic backup.
- Muscle workload is an estimate based on exercise tags. It does not measure muscle growth or recovery.
- The initial progression display is descriptive; advanced individualized overload recommendations are not yet implemented.
- For privacy and reliability, export backups regularly.

## Publish it from an iPhone
The app needs an HTTPS website address for the Home Screen install experience and offline caching.
1. Create a free account at GitHub if you don't already have one.
2. Create a new public repository named `liftlog`.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` from this folder to the repository root (GitHub's mobile website supports file uploads).
4. In the repository, open Settings → Pages. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your site address will look like `https://YOUR-USERNAME.github.io/liftlog/`.
6. Open that address in Safari on your iPhone. Tap Share → Add to Home Screen → Add.
7. Launch LiftLog from the Home Screen.

If you edit the app later, upload the updated files to the same repository. Keep the same site address so the browser can retain its local app data. Export a backup before major updates.

## Local testing
Open `index.html` in a desktop browser for a quick preview. PWA install and offline caching require HTTPS (or localhost).
