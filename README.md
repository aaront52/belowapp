# Magic Photos – setup guide

A personal web app: a fake Photos screen where the card in the photo changes into the real card you hold over the phone.

## 1. Put it online (free, GitHub Pages)
1. On github.com, create a new **public** repo, e.g. `photos`.
2. Upload `index.html`, `manifest.json`, `sw.js` and the three icon files (Add file → Upload files → Commit).
3. Repo **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. After ~1 minute it's live at `https://<your-username>.github.io/photos/`.
   (The camera only works over https, so it must be opened from this address, not as a local file.)

Also upload `icon.png`, `icon-192.png` and `icon-512.png` so the Home Screen icon shows.

## 2. Install on your iPhone
1. Open the link in **Safari** → Share → **Add to Home Screen**.
2. Open it from the Home Screen icon (full screen, no browser bars). Do all setup from the icon, not inside Safari, because the screen size differs.
3. Allow camera access when asked.

## 3. One-time setup (in the app)
1. **Before screenshot:** open your old-card photo in the real Photos app, take a screenshot, then pick it in step 1.
2. **Mark the card:** drag the 4 corners onto the card in the photo.
3. **Line up the camera:** hold a card over the front camera exactly as you'll perform, tap *Capture in 3s*, and drag the corners onto the card. Red **TL** = the card's top-left corner. Use *Rotate/Flip labels* if the card looks turned.
4. **Match the look:** hold a card over the camera and adjust brightness, warmth, corners and soft edge until it blends in.
5. Pick a trigger: secret tap, shake/wave the card, or pass a hand over the camera.

## 4. Performing
- The app opens straight into the fake photo (if "Open straight into performance" is on).
- **Change:** your trigger. **Reset:** two-finger tap. **Setup:** hold the top-left corner for 1 second.
- After the change, once the card is still, the frame freezes and the camera turns off, so it's a still photo again.

## Tips
- Hold the card about 15–25 cm above the front camera. Too close looks blurry (the front camera has fixed focus).
- The green camera dot appears in the status bar while the camera is live. It goes away once the image freezes.
- Open the app and grant camera access before approaching spectators, so no permission pop-up shows.
- Use a before-photo taken in lighting similar to where you perform.
