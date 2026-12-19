# Abdul Fitness — GitHub Pages PWA

This folder contains a ready-to-upload GitHub Pages version of the Personal Fitness App.

## Files to upload to GitHub

Upload **all files inside this folder** to the root of your GitHub repository:

- `index.html` — the complete app code
- `manifest.webmanifest` — lets the phone treat it like an app
- `sw.js` — offline service worker
- `icon-192.png`
- `icon-512.png`
- `apple-touch-icon.png`
- `.nojekyll`
- `README.md` (optional, but helpful)

Do **not** upload the ZIP file itself to GitHub Pages. Unzip it first, then upload the files above.

## Put it on GitHub

1. Go to GitHub and create a new repository, for example `abdul-fitness-app`.
2. Choose **Public** if you want free GitHub Pages. Private-repository Pages may require a paid GitHub plan.
3. In the repo, click **Add file → Upload files**.
4. Drag in `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md`, `icon-192.png`, `icon-512.png`, and `apple-touch-icon.png`.
5. Click **Commit changes**.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch `main` and folder `/ (root)`, then click **Save**.
9. Wait 1–3 minutes. GitHub will show a URL like:

   `https://YOUR-GITHUB-USERNAME.github.io/abdul-fitness-app/`

## Add it to your iPhone home screen

1. Open the GitHub Pages URL in **Safari** on your iPhone. Use Safari, not the GitHub app.
2. Let the app load once while you are online.
3. Tap the **Share** button (square with an arrow).
4. Scroll down and tap **Add to Home Screen**.
5. Name it **Fitness** and tap **Add**.
6. Open it from the new home-screen icon. After the first online load, it should also open offline.

## Important data notes

- Your food, weight, workout, sleep, and profile logs are saved in the browser on your phone using localStorage. They are **not** sent to GitHub.
- A public GitHub repo makes the **code** public. This personal version's code contains your starting profile values (for example age, height, starting weight, and targets). It does not contain logs you enter later.
- If you already used the Muse-hosted app or the single HTML file, export a JSON backup there first (**Profile → Export**), then import it into the GitHub version (**Profile → Import**). Different web addresses have separate browser storage.
- Clearing Safari/browser website data can delete your logs. Export a JSON backup monthly and keep it somewhere safe.

## Updating the app later

If you replace `index.html` with a newer version and the phone still shows the old one, open `sw.js`, change `abdul-fitness-v1` to `abdul-fitness-v2`, commit again, then close and reopen the home-screen app.
