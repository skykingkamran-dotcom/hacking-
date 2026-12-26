# WhiteHat Academy (Windows desktop app)

An Electron-wrapped version of the course browser, set up to auto-build a real
Windows `.exe` installer using GitHub Actions (since building a Windows exe
needs an actual Windows machine, and GitHub's own servers provide one for free).

## How to get your .exe (no local setup needed)

1. Go to https://github.com/new and create a new repository (any name, e.g. `whitehat-academy`).
2. Upload **all files in this folder**, keeping the folder structure exactly as-is —
   especially `.github/workflows/build-windows.yml`. (Drag-and-drop on the GitHub
   "Add file → Upload files" page works, or use `git push` if you're comfortable with git.)
3. Go to the **Actions** tab of your new repo. A workflow run should start automatically
   (or click "Run workflow" if it didn't).
4. Wait ~2–3 minutes for it to finish (green checkmark).
5. Click into the finished run → scroll to **Artifacts** → download
   `WhiteHatAcademy-Windows.zip`.
6. Unzip it — inside is `WhiteHat Academy Setup 1.0.0.exe`. That's your real,
   double-clickable Windows installer.

## If you'd rather build it on your own Windows PC instead

```
npm install
npm run dist
```

The finished installer will appear in the `dist/` folder.

## What's inside

- `index.html` — the course browser UI (28 courses, 12-step outlines each)
- `main.js` — Electron entry point, just opens `index.html` in a desktop window
- `package.json` — build config (uses `electron-builder`, targets `nsis` = Windows installer)
- `.github/workflows/build-windows.yml` — tells GitHub to build the exe on a Windows runner
