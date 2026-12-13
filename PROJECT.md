# ModCube

## Goals and implemented scope
Browser cube-layer puzzle inspired by ICERM's notched cube and modular arithmetic. Sizes 2×2×2, 3×3×3 and 4×4×4; modulus 2–5; Easy and Hard goals. Only shell cubes carry/count numbers. Exactly one unit corner is absent. Drag a visible shell face to turn a layer, Shift-drag or drag the small reference to orbit. Undo, rewind, scramble, reset, solved banner, help and fading signed outcome preview remain available. A responsive color-cycle wheel sits to the left of the puzzle (in the top strip on phones); directional arrows appear during twists and settling animations. Size or modulus changes clear the puzzle/history to a solved shape and explicitly announce the new configuration. New puzzle starts the scramble. Defaults remain 2×2×2, modulus 3, Easy.

## Mathematics
For size n, centers have coordinates in {−(n−1),−(n−3),…,n−1}³. The unique missing point initially is (n−1,n−1,n−1). Cubes are indistinguishable except for position/value; sticker orientations are not tracked. A cube is on the shell iff max |coordinate|=n−1. Shell counts: n³−max(0,n−2)³−1 = 7,25,55. Interior cubes remain neutral zero and are excluded from goals and labels.

Move (axis a, layer l, sign d) rotates every center with p[a]=l by d*pi/2 and adds d modulo m to affected shell values only. Rounding restores exact grid coordinates. Rotations preserve shell membership and carry the unique hole between corners. Layer coordinates include middle slabs, not only outer faces. Inverse negates d. Four identical moves restore positions and add 4 modulo m; lcm(4,m) identical moves restore both. Intersecting moves generally do not commute. Old twelve-turn claim applies only to modulus 3.

Easy: all shell values zero, hole anywhere. Hard: additionally hole at canonical corner. Camera orientation does not enter goals. Changing goal mode preserves state; changing size/modulus starts over. Starting solved display suppresses celebration; first player move or scramble activates checking. Banner persists after a goal is reached but hides while twisting/animating and if further moves break the goal.

## Organization and implementation
- `index.html`: markup, inline SVG color-cycle widget, original board/functional styles, all JS game/renderer/gesture logic. No external runtime libraries. This standalone repository is the current source; `games/modcube` in the surrounding workshop checkout is an older prototype, not this Git checkout.
- `ui.css`: designer-authored flat product UI, loaded after functional styles. White workspace, neutral compact controls, square dialogs, visible size/modulus/goal selectors and mobile layout. Board's ICERM palette is preserved. Local CSS means this is a static two-file app, no longer literally one standalone HTML file; copy both files when deploying.
- `test.cjs`: dependency-free Node/VM mathematical and interaction tests.
- `README.md`, `package.json`: play/publish/testing instructions; `npm test` requires no install.

Canvas 2D renders orthographic 3D polygons with backface culling and mean-depth ordering. Centers render at p/n, cube half-edge .92/n. Interior pieces use neutral gray and no labels. They cannot initiate a twist. Reference uses same camera. Desktop fits a fixed normalized model at scale 138; mobile uses tall 800×1080 coordinates and frame fitting, shared by rendering and picking, with enlarged labels. ResizeObserver redraws. View transforms do not squash cubes.

Blue flat shades sampled from official PNG https://icerm.brown.edu/images/nsf-icerm-logo.png: bright #0095DA, medium #155F8D, dark #1F4467. World X faces bright, Z medium, Y dark; sign-symmetric mapping matches cavity walls/floor. Other values use gold/purple/coral/green ramps. Dominant-normal cartoon bands change discretely during turns. Numeric labels preserve non-color information and are clipped to their own face polygons to prevent text bleeding across edges. Legend includes precisely values 0…m−1.

Picking reverses painter order and unprojects a visible face. Tangent-axis screen velocity infers layer/sign after 12 CSS pixels, then locks the axis. Preview follows up to 90°; >=20px projected movement commits one quarter-turn. Dragging back, Escape, cancellation or capture loss cancels. The signed modulo-m badge is fixed at bottom right, fades with distance, and never follows/obscures cube values. Pointer click focus outline is suppressed; keyboard focus stays inset. Whole reference bounding region including gaps is a camera handle.

History records scramble/player moves. Undo/rewind apply inverses; neither solves optimally. Random scrambles avoid immediate same-layer repetitions but do not promise hardness or a nontrivial final state. Controls lock during sequences/twists. Help explains all rules without cluttering the workspace.

## Color-cycle widget
The inline SVG has one node per selected modulus, evenly spaced at angles −pi/2 + 2*pi*k/m (blue 0 at the top; values increase clockwise). Nodes use the same exact palette as the board, with numerals retained for color-independent identification. A quiet segmented ring remains visible at rest. During a twist, every arc points from k to (k+d+m)%m for the inferred move sign d; negative turns use counterclockwise SVG arcs. This matches the move's arithmetic, not a camera-dependent screen rotation. For modulus 2 both signs swap colors, but the arc sweep still reflects the sign correctly.

`colorCycleGeometry` provides positions, source/destination values and SVG arc paths. Arc endpoints stop outside node circles so arrow tips do not overlap colors. `updateColorCycle` caches the node/arc markup, follows the same signed gesture and opacity ramp as the numeric preview, reverses immediately on drag reversal, and clears on cancellation/return to origin. Settling turns, Undo, scramble and demonstrations also show their actual direction while animating; camera-only orbit does not. Center caption is Colors at rest, Next or Back while turning. An accessible image label describes every transition without per-frame live announcements. The existing live status, numeric legend and signed badge remain available.

CSS positions the pointer-transparent widget in the desktop's left whitespace and the existing reserved top strip on phones, preserving main-cube framing and picking. SVG and CSS are local. Instructions explain the arrows in ordinary color terms. The UI is informational, with no new clickable controls.

## Verification
Run `npm test`. Passed original move/inverse, four/twelve cycles at default m=3, 100 random round trips, gestures, camera/reference, help, preview signs, original colors, responsive frame bounds, Easy/Hard and solved feedback. Extended tests cover every size/modulus combination, all available slabs/directions, shell and interior counts, exact occupancy, unique corner hole, neutral interior values, lcm cycle identities, scrambled inverse recovery and complete legends. Color-wheel tests additionally cover all moduli/signs, node spacing/palette, arc sweeps and endpoint clearance, transitions checked against actual moves, fade/direction reversal, cancellation, animation, camera suppression and no preview mutation. Browser verification status is recorded after deployment below; unit tests are not visual QA.

## Development plan / limitations
Completed size/modulus generalization, shell-only goals, single notch, updated instructions, designer UI CSS, responsive directional color wheel and expanded tests. Remaining: saved/shared games, optimal solver, guaranteed difficulty, physical-device touch trials, keyboard-only layer twisting. Software painter ordering can misorder intersecting faces during animations; there is no depth buffer/collision simulation. Inference can be ambiguous near grazing faces; rotate camera and grab a different face. A moving missing corner is a combinatorial rule, not a mechanical-build claim. Mid-gesture viewport resizing is not specifically optimized. No whole-state persistence.

## Run/deploy
Open `index.html` with adjacent `ui.css`, or serve directory with `python3 -m http.server`. Repo https://github.com/johncbowers/ModCube publishes main/root via GitHub Pages at https://johncbowers.github.io/ModCube/ . Push both source/styles plus docs/tests; confirm deployed asset versions before claiming live verification.

## Current verification / publication status (2026-12-13)
The previous larger-cube/modulus revision is on remote main (`810cca6`). The color-wheel feature was committed as `4135124` and pushed successfully to main. GitHub Pages at https://johncbowers.github.io/ModCube/ was then opened and confirmed to contain the new widget. The local standalone checkout is `repos/ModCube` under the workshop workspace.

The full dependency-free Node/VM suite passes, including the wheel geometry/behavior checks. Static checks also passed unique HTML IDs/accessibility references, balanced CSS and phone top-strip sizing. Local headless Chrome failed and file URLs were blocked by the browser tool; those attempts did not establish local-browser QA.

Actual published-page verification succeeded in the in-app browser: desktop at the normal 1280×720 viewport, a 375×812 phone viewport with five colors, two-color and four-color selections, a real layer drag showing Back/counterclockwise arcs and the correct Blue→Coral transition at modulus 4, and Undo. The phone page had no horizontal overflow and the wheel used pointer-events:none. The temporary phone viewport was reset. A live mid-turn screenshot was captured showing the curved arrows beside the model. Drag-reversal and cancellation timing are covered by the automated interaction checks; physical-device touch testing remains outstanding.

Feature code and documentation are published to the existing repository; no build step is required. Existing renderer/solver limitations remain as above.
