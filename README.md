# Life Lessons Deck

A calm, offline-first personal library for storing, organizing, bulk importing, and presenting life lessons one slide at a time. Built as pure static HTML, CSS, and JavaScript with zero external dependencies and ready for **GitHub Pages**.

## Files Included

- `index.html` - Complete self-contained app (Dark, OLED, and Warm Paper themes, search/filter/sort, source filter, bulk Paste JSON importer, Markdown/JSON export, and full-screen Slide Presentation Mode).
- `.nojekyll` - Tells GitHub Pages to serve all files directly without Jekyll processing.
- `manifest.webmanifest` & `favicon.svg` - Subpath-safe PWA manifest and SVG icon for installing on desktop or mobile.
- `sw.js` - Scoped offline service worker cached strictly per repository subpath.
- `404.html` - Static fallback page that links cleanly back to the project root on GitHub Pages.

## Deploy on GitHub Pages (30-Second Setup)

1. Create a new public repository on GitHub (for example, `life-lessons-deck`).
2. Upload **all files** from this folder into the root of the repository (including the hidden `.nojekyll` file), or push them via Git:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: Life Lessons Deck"
   git branch -M main
   git remote add origin https://github.com/Lordhussnain/life-lessons-deck.git
   git push -u origin main
   ```

3. Open the repository on GitHub and go to **Settings > Pages**.
4. Under **Build and deployment > Source**, choose **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait 1 to 2 minutes, then visit:
   `https://lordhussnain.github.io/life-lessons-deck/`

## GitHub Pages Compatibility Notes

- **Relative paths only:** All asset, icon, manifest, and service worker references use `./` so the site works at both `username.github.io/<repo>/` and custom domains.
- **Namespaced storage:** All `localStorage` keys are prefixed with `life_lessons_deck_v1:` so lessons never collide with other sites hosted under the same `lordhussnain.github.io` origin.
- **Scoped offline cache:** The service worker derives its cache key from `self.registration.scope` and only intercepts requests inside its own repository URL.
- **Hash routing:** Slide mode uses `#present` rather than root-level paths to prevent 404 errors on refresh.
- **Private local data:** Lessons are stored strictly in each browser's local storage. Use **Settings > Export JSON Backup** periodically to back up or transfer lessons across devices.
