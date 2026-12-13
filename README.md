# ModCube

A browser puzzle combining cube-layer turns and modular arithmetic, inspired by ICERM's notched cube.

Choose **2×2×2, 3×3×3 or 4×4×4** and **modulus 2–5**. Every size has exactly one missing corner cube. Only the outer shell carries numbers; interior pieces are neutral and do not count toward solving.

- **New puzzle** scrambles; drag a visible cube face to twist a layer. Each quarter-turn adds 1 or subtracts 1 modulo the chosen modulus on affected shell cubes.
- The color wheel shows how each color changes. Its arrows fade in during a twist and reverse when you drag the other way; it adapts to the selected modulus. The signed preview shows the same change. Release to commit; drag back or Escape to cancel.
- **Easy:** every shell value zero, hole anywhere. **Hard:** also match the reference corner.
- Drag the small reference, Shift-drag, or arrow keys to look around. Camera angle never affects the goal.
- Size/modulus changes start over; changing Easy/Hard preserves the puzzle.
- **?** explains all controls. **More** contains animation/scramble settings, rewind, reset and a four-turn experiment.

Open `index.html` with adjacent `ui.css`. No build, installation, runtime libraries or network connection needed. With Node 22+: `npm test` (no npm install).

Read `PROJECT.md` before continuing development. `index.html` holds the game; `ui.css` is the flat product styling; `test.cjs` covers arithmetic, occupancy, inverses, gestures and goals across every size/modulus.

Published from main/root at https://johncbowers.github.io/ModCube/ . Independent interpretation, not official logo artwork/endorsement.
