# JAHIN CUBE

**Ultimate Rubik's Cube Solver & 3D Simulator**

Designed & Developed by EKRAMUL KABIR JAHIN
JAHIN ARTS STUDIO & IT CENTRE

© 2026 JAHIN ARTS STUDIO & IT CENTRE. All Rights Reserved.

---

## What it does

JAHIN CUBE is a single-page web application for 3×3 Rubik's cubes.

- **Solve Cube.** Checks the cube, finds a two-phase solution, verifies it against your original cube, and shows it with the move count. You can step through the moves, play them back with animation, jump to any move, copy the notation, or apply the whole solution at once.
- **Camera Scan.** Captures the six faces with the device camera (if you allow it) or from photos. Each face is identified by its centre sticker, and the app works out each face's rotation from the whole cube. Uncertain stickers are flagged and can be corrected by tapping them.
- **Manual Input.** Paint the 54 stickers with the six standard colours. Undo and redo, reset a face or the whole cube, and a live colour check shows why a cube is invalid.
- **3D Simulator.** Orbit, zoom and reset the view. Apply the 18 standard moves, scramble randomly or enter a custom scramble, undo and redo moves, and time your solve. The timer stops when the cube is solved.
- **Home, Learn, Algorithms, History, Settings, About.** A dashboard with your best time and recent solves, stage notes for CFOP and the two-phase method, a library of standard algorithms, saved solve times and solver runs, appearance settings, and the About page.

## Running it

### Open the built file

The whole application is one file: `dist/index.html`.

1. Open `dist/index.html` in a current browser (Chrome, Edge, Firefox or Safari).
2. The 3D view and the Inter font load from public CDNs (cdn.jsdelivr.net and fonts.googleapis.com), so you need an internet connection for those. If Three.js cannot load, the net view and every other feature still work.

To use the camera, the browser must allow access when asked. Camera access works from a secure origin (https, or localhost when served). If the camera is unavailable, use **Choose or take a photo** instead.

### Serve it locally (optional)

Any static server works, for example:

```bash
npx serve dist
# or
python3 -m http.server --directory dist 8080
```

Then open the address it prints, such as `http://localhost:8080`.

## Building from source

The source is in `src/`. The build step inlines the engine into the page template and writes a single file.

```bash
node build.js
```

This reads `src/engine.js` and `src/app.html` and writes `dist/index.html`.

Requirements: Node.js 18 or newer. The build has no npm dependencies.

## Project layout

```
jahin-cube/
├── src/
│   ├── engine.js      Cube model, validation, move tables and the two-phase solver (no DOM)
│   └── app.html       Page template: styles, views, 3D viewer, camera scanner, routing
├── dist/
│   └── index.html     Built single-file application (generated)
├── tests/
│   ├── engine.test.js     Consistency checks and solver verification on random scrambles
│   ├── invalid.test.js    Rejection of impossible cube states
│   └── e2e.js             Browser tests (Playwright, headless Chromium)
├── build.js           Inlines the engine into the template
└── README.md
```

## Testing

### Engine tests

```bash
node tests/engine.test.js
node tests/invalid.test.js
```

`engine.test.js` checks that the cubie model matches the facelet model on random move sequences, that the moves preserve the solver's sub-group invariants, and that the solver's output is verified against the cube. `invalid.test.js` checks that impossible states (swapped stickers, twisted corners, flipped edges, swapped pieces) are rejected with the right message.

### Browser tests

`tests/e2e.js` drives the built page in headless Chromium. It needs Playwright and a local copy of Three.js r128. Its requests to the CDN are served from disk, so the test runs offline.

```bash
npm install playwright three@0.128.0 --prefix ./.test-deps
npx playwright install chromium
PLAYWRIGHT_PATH=./.test-deps/node_modules/playwright \
THREE_DIR=./.test-deps/node_modules/three \
node tests/e2e.js
```

Set `PLAYWRIGHT_PATH` to the Playwright package and `THREE_DIR` to the Three.js package folder. Without them, the test looks for Playwright in the default module path and Three.js in `/tmp/three/package`.

## How the solver works

The solver follows the two-phase method (after Herbert Kociemba). This implementation is independent and does not reuse his source code.

1. **Validation.** Each colour appears nine times, the centres are fixed, every corner and edge is a real piece, corner twists sum to zero, edge flips sum to zero, and corner and edge permutation parity match. Anything else is rejected with a plain-language message.
2. **Phase 1.** Moves the cube into the group ⟨U, D, R2, L2, F2, B2⟩ by orienting all corners and edges and placing the four middle-layer edges in the middle layer. Pruning tables computed at start-up guide the search.
3. **Phase 2.** Finishes the permutation using only U, D, R2, L2, F2 and B2, again with pruning tables.
4. **Verification.** The joined solution is applied to the original facelet colours. It is shown only if the cube comes out solved.

Solutions are valid but not guaranteed to be shortest. Typical solutions are 20 to 30 moves. Tables take about 1.5 seconds to build the first time you solve. The search stops after 20 seconds and reports that it ran out of time.

## Camera scanning notes

- The scanner samples the central square of each photo as a 3×3 grid and classifies each sticker by hue and saturation.
- Good, even light and a square, centred face give the best results. Glare, shadows and motion blur reduce accuracy.
- The app assumes the standard colour scheme: white opposite yellow, red opposite orange, and green opposite blue.
- Stickers with low confidence are outlined. Tap any sticker to change its colour before building the cube.
- Scanning does not send photos anywhere. Everything runs in the browser.

## Data and privacy

Your current cube, timed solves, solver runs and settings are stored in this browser's local storage. Nothing is sent to a server. Clear them from **Settings → Data**.

## Known limits

- The six sticker colours are fixed to the standard scheme. A custom colour picker is not available for the cube itself, because the solver depends on the standard colours. The appearance colour pickers apply only to the interface.
- Camera scanning has not been tested on physical cubes or a range of phones. Expect to correct a few stickers in some scans.
- The Learn section explains CFOP and the two-phase method in text. The solver does not output CFOP stages.
- Not included: the beginner method, a tutorial system, sound settings and a packaged project ZIP.

## Third-party software

- **Three.js** (r128, MIT licence), including its OrbitControls, for 3D rendering.
- **Inter** typeface, licensed under the SIL Open Font License, loaded from Google Fonts.

Original JAHIN CUBE code is © 2026 JAHIN ARTS STUDIO & IT CENTRE. All Rights Reserved.

## Credits

Designed & Developed by EKRAMUL KABIR JAHIN, 
JAHIN ARTS STUDIO & IT CENTRE
