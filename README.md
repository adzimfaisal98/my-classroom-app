# Permata Anis Token Board (offline PWA)

Everything is in this folder: no server, database, fonts or scripts are loaded from the internet.

## Put it on GitHub Pages
1. Create a new GitHub repository (for example `token-board`).
2. Upload **the contents of this folder** (index.html, app.js, sw.js, manifest.webmanifest, style.css, fonts/, icons/, .nojekyll) to the repository root.
3. In the repository, open Settings > Pages. Under Build and deployment, choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute the app is live at `https://YOUR-NAME.github.io/token-board/`.

Pages must be served over HTTPS (GitHub does this) for the offline mode to work.

## Install on iPad or iPhone
1. Open the address in **Safari** and wait for the board to appear (this saves it for offline use).
2. Tap Share, then **Add to Home Screen**, then Add.
3. Open it from the Home Screen icon. It runs full screen and works without internet.

## Student names and privacy
Nothing personal is in the code. Names, pictures and settings are typed in Teacher settings (press and hold the Teacher button) and stored only in that device's browser storage. They are never sent anywhere. Clearing Safari website data removes them.

## Updating the app
Replace the files in the repository. The offline copy refreshes the next time the app is opened with internet; close and reopen it once to see the update.

## Notes
- iPhone Safari does not offer a browser full-screen mode, so "Therapy mode" hides the settings controls and the Home Screen app is already full screen. iPad Safari tabs can use full screen.
- Printing from the Home Screen app uses the iOS share sheet: choose Print there.
