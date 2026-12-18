# Hangboard

A hangboard timer and training log that runs in your phone's browser. It works offline, and your data stays on the phone.

## Put it online (GitHub Pages)

1. Upload every file in this folder to the root of a public GitHub repo.
2. In the repo, go to **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, then save.
3. After about a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open the link in Chrome, tap ⋮, then **Add to Home screen** (or **Install app**).

Always open it from the Home Screen icon. That copy runs full screen, works offline and keeps its own storage.

## Notes

- Beeps: on iPhone the ringer switch has to be on. Tap Start to enable sound.
- The screen stays awake while the timer runs. If you lock the phone mid-set, the timer catches up when you come back.
- Your log is stored only on this phone. Use **History → Export file** every so often as a backup, and **Import** to restore or move it to a new phone. Importing adds entries and never overwrites existing ones.
- Updating the app: edit the files, bump `VERSION` in `sw.js`, and push. Your log isn't affected.
