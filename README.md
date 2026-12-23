# Trips

Edo's travel app. One app for phone and desktop: windows 1000px or wider show the trip list and the selected trip side by side.

- iPhone: Safari → Share → Add to Home Screen.
- Mac: Safari → File → Add to Dock, or Chrome → ⋮ → Cast, save and share → Install page as app.

- `index.html`, `sw.js`, `manifest.webmanifest`, icons: the app (works offline after first open).
- `data.enc`: trip data, encrypted with AES-256-GCM (key from PBKDF2-SHA256 over a passphrase). Without the passphrase it is unreadable.
- `encrypt.py`: produces `data.enc`. Updated daily by a scheduled task.
