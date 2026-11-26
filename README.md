# Marble Tower — release package

A peaceful idle game: marbles fall down a 70-stage tower. Every stage has its own name, signature label and description. Single-file game, works offline, installable to the phone home screen.

## Put it on GitHub Pages
1. Create a repo (e.g. `marble-tower`) and upload everything in this folder EXCEPT `src/` (optional to include): `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`.
2. Repo Settings → Pages → Deploy from branch → `main` / root → Save.
3. Open `https://YOURNAME.github.io/marble-tower/` on your phone.
4. Install: iPhone Safari → Share → Add to Home Screen. Android Chrome → menu → Install app.

Saves live in the browser (localStorage), per device. Updating the game keeps saves. To force players onto a new build, bump `V` in `sw.js`.

## Rebuilding from source
`src/` holds engine.js, tower.js, econ.js, collect.js, app.js, template.html and build.py. Put them in one folder, run `python3 build.py`, and it writes a fresh `index.html`.

## Known limits
- Tested in desktop Chromium emulating a phone, not on a physical phone; sound untested by ear.
- Stage names/descriptions are generated from each stage's layout; layouts for stages 1–30 differ from early versions.
- Pacing: stage 10 ≈ 36 min, stage 20 ≈ 6.6 h, stage 29 ≈ 25 days with no ascending or tapping.
