# Smiley Merge — Web Prototype (no Mac needed)

Open `index.html` in any modern browser (iPhone Safari included). Drag a face onto an adjacent one to merge. When a cell has Eyes+Mouth+Accessory, it pops with a plop.

## Quick host (GitHub Pages)
1) Create a repo, upload these files.
2) Settings → Pages → Deploy from branch → root `/`.
3) Visit the URL on iPhone → Safari → Share → Add to Home Screen (PWA).

## Local test on iPhone
- AirDrop or email the folder to your Mac/PC and host with any simple HTTP server, or
- Serve from your PC with e.g. `python -m http.server` then visit your LAN IP from iPhone.

## Next steps
- Replace emojis with 25× sprite images (eyes/mouth/accessory).
- Add gravity/cascades and confetti on pop.
- Add goals/timers and high scores.
