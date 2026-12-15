# Mandarin Pattern Deck

75 Mandarin sentence-pattern flashcards in five tiers, with a pinyin toggle, Read / Produce / Build modes, audio and spaced repetition. It installs as an app and works offline.

## Put it on GitHub Pages

1. Create a repository (for example `pattern-deck`).
2. Upload everything in this folder to the root of the repository, including the hidden `.nojekyll` file. On the GitHub website: **Add file → Upload files**, then drag the contents of the folder in.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute the app is live at `https://<your-username>.github.io/pattern-deck/`.

All paths are relative, so it works from a project subpath or a custom domain.

## Install it

- **iPhone / iPad (Safari):** Share → Add to Home Screen.
- **Android (Chrome):** menu → Install app.
- **Desktop Chrome / Edge:** the install icon in the address bar.

## Progress

Progress is saved in the browser on each device. To move it to another device, open **Settings → Export progress**, then **Import** the file on the other device. On iOS, the installed home-screen app keeps its own storage, separate from Safari.

## Updating the app

When you change `index.html`, also change `VERSION` in `sw.js` (for example to `pattern-deck-v2`) so installed copies pick up the new files.
