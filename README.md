# SongForge

**Write · Explore · Create** — a responsive indie-rock songwriting companion.

## What's included
- Responsive desktop and mobile interface.
- Song notebook with editable sections and automatic saving in the browser's local storage.
- Rhyme and near-rhyme suggestions, similar-word prompts, and lyrical image starters.
- Creative writing prompts and starter suggestions in the Song Assistant.
- Indie-rock chord progression explorer with simple browser-generated audio previews.
- Installable PWA manifest, custom mountain-and-sun logo, and basic offline caching.

## Run locally
Open `index.html` in a browser. For PWA installation and offline support, serve the folder over HTTPS or localhost (for example, with VS Code Live Server).

## Publish as a website with GitHub Pages
1. Open the repository's **Settings** on GitHub.
2. Select **Pages** in the left sidebar.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. The workflow in `.github/workflows/pages.yml` will build and publish the site automatically whenever changes are pushed to `main`.
5. Wait for the **Publish SongForge to GitHub Pages** workflow to complete successfully. The site URL is `https://paulclark-boop.github.io/newapp/`.

Once published over HTTPS, open the site on your phone and use your browser's **Add to Home Screen** / **Install app** option.

## Notes
This is the first working front-end prototype. Songs are stored locally in the browser on the device where they are written; there is no account or cloud sync yet. The Song Assistant currently offers built-in creative prompts rather than a connected AI model. A secure server-side AI connection and cross-device song sync can be added in a later phase.
