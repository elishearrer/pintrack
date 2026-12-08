# PinTrack — iPhone-ready bowling tracker

## What's included
- Mobile-first light design
- Add and save final game scores (0–300)
- Sheridan Lanes / AMF quick suggestions
- Date, ball, lane, and oil/line notes
- Average, high/low game, recent scores, history
- Two-handed bowling profile and ball weight
- Local-device storage and JSON data export
- PWA manifest, icons, and offline service worker

## Publish it for iPhone
This folder must be hosted at an HTTPS address before iPhone installation. A simple free option is GitHub Pages:
1. Sign in to GitHub and create a new **public** repository named `pintrack`.
2. Upload all files in this folder to the repository root (not the containing folder).
3. In repository Settings → Pages, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. Wait for GitHub Pages to provide the HTTPS website address.
5. On iPhone, open that address in Safari → Share → Add to Home Screen → turn on Open as Web App → Add.

## Important
Games are stored locally in the browser on the device. They do not sync between devices. Export your data from the Stats tab periodically. Automatic import from bowling-center scoring monitors is not implemented; manual final-score entry is included.
