# ModCube

A browser puzzle combining cube-layer turns and arithmetic modulo 3, inspired by ICERM's seven-cube logo.

## Play

Open `index.html` in your browser. No installation, build, server, or network connection is needed.

- Click **New puzzle**, then drag a cube face to twist a layer.
- Every turn adds **1** or subtracts **1**, modulo 3, on the cubes in that layer. The floating preview shows which change will be applied. Release to commit, or drag back / press Escape to cancel.
- **Easy** (default): make every cube blue/0. The missing corner can be anywhere.
- **Hard**: make every cube blue/0 and match the missing corner in the reference.
- Drag the small reference logo, or Shift-drag anywhere, to rotate the camera. Arrow keys also rotate the view. Camera orientation does not affect the goal.

The **?** button explains all rules and controls. **More** contains scramble length, animation speed, rewind, solved-state reset, and the four-turn demonstration.

## Run and test

Open `index.html` directly, or optionally run `python3 -m http.server 8000` here and visit http://localhost:8000/ .

With Node.js 22 or newer:

```sh
npm test
```

No `npm install` is required. Tests cover move inverses, modular cycles, scramble reversal, gestures, help, shading, camera controls, both difficulty goals, and solved feedback. The tests use a DOM/canvas stub; actual browser visual QA is still needed.

## GitHub Pages

After the files are pushed, open the repository's **Settings → Pages**. Select **Deploy from a branch**, choose **main** and **/(root)**, and save. After deployment succeeds the expected URL is https://johncbowers.github.io/ModCube/ . This source push does not itself enable Pages.

## Development

`index.html` contains all HTML, CSS, game logic and rendering. `test.cjs` is a dependency-free test runner. Read `PROJECT.md` for mathematical rules, decisions, completed work, tests and known limitations before continuing development.

Independent geometric interpretation inspired by ICERM's cube; not exact official logo artwork or an endorsement. Blue face tones were sampled from the official logo. No external runtime assets or libraries are used.
