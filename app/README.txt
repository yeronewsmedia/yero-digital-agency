# YDA — YERO DIGITAL AGENCY app

## Files
- `index.html`: customer app and founder dashboard
- `manifest.webmanifest`: installable app settings
- `sw.js`: offline cache
- `icons/`: app icons

## Publish on GitHub Pages
1. Upload the contents of this folder (not the folder itself) into the root of your existing `yero-digital-agency` repository.
2. Keep your existing `index.html` website safe first by renaming it to `index-website-backup.html`.
3. Upload this app's `index.html`, `manifest.webmanifest`, `sw.js`, and `icons` folder.
4. Commit the changes and open `https://yeronewsmedia.github.io/yero-digital-agency/`.
5. On Android Chrome, open the website, tap the browser menu (⋮), then choose **Install app** or **Add to Home screen**.

## Founder dashboard
- Tap **Founder dashboard** and use initial PIN `2468`.
- Immediately change the PIN to a 6–12 digit PIN.
- The dashboard stores its lead tracker in the current browser/device. Export a backup regularly.
- Customer requests sent from their phones open WhatsApp to +232 71 597 493. They do not automatically sync into the local dashboard; add incoming WhatsApp/phone enquiries manually.

## Important security and data notes
This is a static first release. The dashboard PIN is a convenience lock, not server-grade authentication. Do not store sensitive customer information or passwords in it. A true multi-device admin dashboard with synchronized customer orders requires a secure backend/database and authentication service.
