# ModCube

## Goals and implemented scope
Browser cube-layer puzzle inspired by ICERM's notched cube and modular arithmetic. Sizes 2×2×2, 3×3×3 and 4×4×4; modulus 2–5; Easy and Hard goals. Only shell cubes carry/count numbers. Exactly one unit corner is absent. Drag a visible shell face to turn a layer, Shift-drag or drag the small reference to orbit. Undo, rewind, scramble, reset, solved banner, help and fading signed outcome preview remain available. Size or modulus changes clear the puzzle/history to a solved shape and explicitly announce the new configuration. New puzzle starts the scramble. Defaults remain 2×2×2, modulus 3, Easy.

## Mathematics
For size n, centers have coordinates in {−(n−1),−(n−3),…,n−1}³. The unique missing point initially is (n−1,n−1,n−1). Cubes are indistinguishable except for position/value; sticker orientations are not tracked. A cube is on the shell iff max |coordinate|=n−1. Shell counts: n³−max(0,n−2)³−1 = 7,25,55. Interior cubes remain neutral zero and are excluded from goals and labels.

Move (axis a, layer l, sign d) rotates every center with p[a]=l by d*pi/2 and adds d modulo m to affected shell values only. Rounding restores exact grid coordinates. Rotations preserve shell membership and carry the unique hole between corners. Layer coordinates include middle slabs, not only outer faces. Inverse negates d. Four identical moves restore positions and add 4 modulo m; lcm(4,m) identical moves restore both. Intersecting moves generally do not commute. Old twelve-turn claim applies only to modulus 3.

Easy: all shell values zero, hole anywhere. Hard: additionally hole at canonical corner. Camera orientation does not enter goals. Changing goal mode preserves state; changing size/modulus starts over. Starting solved display suppresses celebration; first player move or scramble activates checking. Banner persists after a goal is reached but hides while twisting/animating and if further moves break the goal.

## Organization and implementation
- `index.html`: markup, original board/functional styles, all JS game/renderer/gesture logic. No external runtime libraries.
- `ui.css`: designer-authored flat product UI, loaded after functional styles. White workspace, neutral compact controls, square dialogs, visible size/modulus/goal selectors and mobile layout. Board's ICERM palette is preserved. Local CSS means this is a static two-file app, no longer literally one standalone HTML file; copy both files when deploying.
- `test.cjs`: dependency-free Node/VM mathematical and interaction tests.
- `README.md`, `package.json`: play/publish/testing instructions; `npm test` requires no install.

Canvas 2D renders orthographic 3D polygons with backface culling and mean-depth ordering. Centers render at p/n, cube half-edge .92/n. Interior pieces use neutral gray and no labels. They cannot initiate a twist. Reference uses same camera. Desktop fits a fixed normalized model at scale 138; mobile uses tall 800×1080 coordinates and frame fitting, shared by rendering and picking, with enlarged labels. ResizeObserver redraws. View transforms do not squash cubes.

Blue flat shades sampled from official PNG https://icerm.brown.edu/images/nsf-icerm-logo.png: bright #0095DA, medium #155F8D, dark #1F4467. World X faces bright, Z medium, Y dark; sign-symmetric mapping matches cavity walls/floor. Other values use gold/purple/coral/green ramps. Dominant-normal cartoon bands change discretely during turns. Numeric labels preserve non-color information and are clipped to their own face polygons to prevent text bleeding across edges. Legend includes precisely values 0…m−1.

Picking reverses painter order and unprojects a visible face. Tangent-axis screen velocity infers layer/sign after 12 CSS pixels, then locks the axis. Preview follows up to 90°; >=20px projected movement commits one quarter-turn. Dragging back, Escape, cancellation or capture loss cancels. The signed modulo-m badge is fixed at bottom right, fades with distance, and never follows/obscures cube values. Pointer click focus outline is suppressed; keyboard focus stays inset. Whole reference bounding region including gaps is a camera handle.

History records scramble/player moves. Undo/rewind apply inverses; neither solves optimally. Random scrambles avoid immediate same-layer repetitions but do not promise hardness or a nontrivial final state. Controls lock during sequences/twists. Help explains all rules without cluttering the workspace.

## Verification
Run `npm test`. Passed original move/inverse, four/twelve cycles at default m=3, 100 random round trips, gestures, camera/reference, help, preview signs, original colors, responsive frame bounds, Easy/Hard and solved feedback. Extended tests cover every size/modulus combination, all available slabs/directions, shell and interior counts, exact occupancy, unique corner hole, neutral interior values, lcm cycle identities, scrambled inverse recovery and complete legends. Browser verification status is recorded after deployment below; unit tests are not visual QA.

## Development plan / limitations
Completed size/modulus generalization, shell-only goals, single notch, updated instructions, designer UI CSS and expanded tests. Remaining: saved/shared games, optimal solver, guaranteed difficulty, physical-device touch trials, keyboard-only layer twisting. Software painter ordering can misorder intersecting faces during animations; there is no depth buffer/collision simulation. Inference can be ambiguous near grazing faces; rotate camera and grab a different face. A moving missing corner is a combinatorial rule, not a mechanical-build claim. Mid-gesture viewport resizing is not specifically optimized. No whole-state persistence.

## Run/deploy
Open `index.html` with adjacent `ui.css`, or serve directory with `python3 -m http.server`. Repo https://github.com/johncbowers/ModCube publishes main/root via GitHub Pages at https://johncbowers.github.io/ModCube/ . Push both source/styles plus docs/tests; confirm deployed asset versions before claiming live verification.

## Current verification / publication status (2026-12-12)
All dependency-free Node/VM tests pass for this revision. Actual Canvas output was captured using a native Canvas harness and visually inspected for desktop and phone proportions; this exercises renderer code, not browser layout or pointer delivery. Real-browser testing could not be completed: no browser executable is installed locally, installation is blocked, and the separate cloud browser cannot reach the local server. Physical-device touch QA is outstanding.

Changes are committed locally. GitHub push was attempted and failed because this workspace has no credentials; the existing published game is still the earlier version. A recovery bundle includes source and git patches. Apply/push those commits from an authenticated checkout, run the tests again, then check Pages before marking deployment verified.
