# ModCube alpha

## Goals and implemented requirements
Self-contained 3D puzzle inspired by Rubik-style layer turns, arithmetic modulo 3, and ICERM's 2 × 2 × 2 cube with its nearest corner removed. Seven separated cubes, numeric phase colors, animated signed layer turns, reference shape, scramble length/speed, four-turn demo, Undo, Rewind, reset and keyboard/pointer orbit are implemented. Drag a visible cube face to twist directly; Shift-drag orbits. The twelve signed layer-turn buttons have been removed. Touch dragging on the main puzzle twists; dragging the small reference logo orbits; Reset view resets the camera. Arrow keys also orbit. Artwork is an independent interpretation, not exact logo artwork.

## Mathematics and algorithms
Each cube has center p in {−1,+1}³ and phase in Z/3Z. Seven occupied positions leave one empty. Initially (+1,+1,+1) is absent and every phase is 0. Rendering uses centers p/2, edge length 0.92 (gaps), and colors 0 blue, 1 gold, 2 purple.

Move (axis a, layer l, direction d) selects all cubes with p[a]=l, rotates by d*pi/2 about fixed world axis a, and adds d modulo 3 to their phase. Coordinates round to integers after commitment. Inverse negates d. Four identical turns restore positions and add d modulo 3; twelve restore the entire state. Intersecting layers generally do not commute. Cube identities and sticker orientations do not matter. Easy (default) is solved when all seven phases are zero regardless of the empty corner; Hard additionally requires the canonical corner absent. `solved(state, mode)` supports explicit checks as well as the active mode.

Random scramble resets solved state then makes 4/8/16 legal turns, excluding consecutive same-layer choices. It does not guarantee difficulty or a nontrivial end state; accidental solved states are reported. Undo reverses recorded turns including scrambles. Rewind reverses all history, rather than solving optimally. Player-turn count excludes scrambles and decreases upon undoing a player turn.

## Architecture and decisions
- `index.html`: all markup, CSS, pure move logic, camera, animation and renderer. No libraries, network requests, assets or build.
- `README.md`: play, standalone testing and GitHub Pages setup. `package.json` exposes `npm test` with no dependencies. `.nojekyll` supports static Pages hosting.
- `test.cjs`: Node-only mathematical and interaction checks, DOM/canvas stub and simulated animation frames.
- Canvas 2D renders 3D polygons using an orthographic camera (y rotation, then x rotation), backface culling and mean-depth painter ordering. Default yaw −45° and pitch asin(1/sqrt(3)) reveal positive x/y/z faces and the canonical hole. Reference uses the same camera but no turn animation.
- `performSequence` serializes turns and locks move controls. `animateTurn` animates rotation, then commits positions and modular colors together. It can start from a gesture's current angle to avoid jumping back to zero on release.
- History stores scramble/player turns; rewind/undo pop entries and apply inverse moves. This is not a shortest-path solver.

## Cartoon shading and sampled logo colors
The blue-phase ramp was sampled from opaque flat areas of the official PNG at https://icerm.brown.edu/images/nsf-icerm-logo.png on 2026-12-12: bright #0095DA (RGB 0,149,218), medium #155F8D (21,95,141), dark #1F4467 (31,68,103). Source PNG is an intermediate reference, not a runtime dependency. X-normal faces use bright, Z-normal medium, and Y-normal dark; both normal signs use the same tone. At the logo camera this matches cyan right, medium left, dark top, and the complementary cavity wall/floor colors. No ambient multiplier modifies these sampled fills.

`facePalettes` supplies hand-chosen corresponding three-tone ramps for gold and purple. `faceColor` selects by dominant absolute world-normal component, producing flat cartoon bands. During turns a face can change bands at a dominant-axis boundary; this is intentional art direction, not physical lighting. Camera orbit alone never changes shading. Phase numerals have a dark outline to remain legible on bright faces. Geometry, gestures and modular moves are unchanged. Tests cover exact axis colors on both signs, three distinct tones per phase, and band membership during rotations. Actual browser visual verification remains outstanding.

## Direct manipulation
`pickFace` tests visible face polygons in reverse painter order (main pile only) and unprojects the pointer to that face plane. An unmodified pointer-down on the main puzzle selects twist mode; dragging the miniature reference logo or holding Shift at pointer-down selects camera orbit. `onReference` computes a padded projected bounding box of the miniature, including its gaps and missing corner, at the current camera angle. Its hover cursor and caption advertise dragging. Changing Shift midway does not change the active gesture mode. Empty-space unmodified clicks explain how to grab a face.

The grabbed face supplies two candidate rotation axes tangent to that face. `turnTangent` numerically projects positive-rotation velocity at the grabbed surface point. After 12 CSS pixels of motion, `inferTurn` selects the candidate most aligned in absolute value with the drag, and locks its axis/layer. Signed displacement along that tangent determines direction and angle, clamped to ±90° at 100 pixels. Highlight previews the layer, and geometry follows the drag. Release at >=20 projected CSS pixels commits one quarter-turn (including modular arithmetic); shorter gestures, Escape, pointer cancellation or lost capture cancel without changing state/history. Dragging back near the origin cancels on release. Shift-dragging adjusts yaw/pitch, never state. Camera keyboard/reset and move operations are guarded during twisting.

## Instructions and outcome preview
A ? button beside the title opens a native modal `dialog` with a labeled heading and Close button. Native dialog behavior supplies Escape dismissal, modal focus containment and focus restoration. Expanded rules cover the goal, drag/commit/cancel, integer phases 0–2, explicit +1 and −1 modulo-3 cycles, camera controls, Undo/Rewind/Reset and the four/twelve-turn experiment. The main board retains only a short controls reminder. Opening help cancels an uncommitted gesture without a move.

`updateTurnBadge` renders a pointer-transparent DOM badge anchored 12 CSS pixels from the bottom-right corner of the game view. It no longer tracks the grabbed cube, keeping phase numerals unobscured during drags. It fades in proportionally to projected CSS-pixel drag distance (saturating at 60 pixels) with a 100 ms opacity transition. Its +1/−1 modulo-3 value tracks direction reversal, and its caption distinguishes a too-short drag from one ready to commit. It fades out on release, cancellation, help opening or camera orbit. Reference-logo drag tests verify an unmodified drag changes yaw/pitch while preserving cube state/history and keeping the arithmetic badge hidden. The existing live-status text provides the accessible equivalent; the visual badge has aria-hidden=true to avoid repeated announcements. Cube numbers still change only at commitment after animation.

## Interface hierarchy
An editor-agent source review identified setup/demo controls competing with play, duplicate feedback, and misleading action names. Implemented a single board layout with no sidebar: title + ?; 3D view/reference and phase legend; New puzzle (primary), Undo, Reset view, quiet turn count; one contextual live status; brief drag reminder; collapsed More section. Removed the alpha/experimental header, subtitle, axis triad, permanent axis-preview line, technical footer and off-blue statistic.

More contains scramble length, animation speed, Rewind moves, Show solved state and Four-turn demonstration. New puzzle starts a fresh scramble (formerly Scramble); Reset view changes only the camera (formerly Logo view). Rewind moves accurately describes reversing history, rather than suggesting an optimal solver. Show solved state explicitly clears puzzle/history. Detailed explanations and attribution remain in ?. DOM IDs and puzzle logic are unchanged. This hierarchy was reviewed from source, not observed in a browser; responsive appearance/focus still require manual QA.

## Canvas focus styling
Pointer-down marks focus origin as pointer before focusing the canvas for key handling. Pointer-focused canvas has no visible outline, avoiding the click border that overlapped the legend. Keyboard focus retains a gold ring inset 5px inside the canvas. Arrow/Tab navigation switches the origin to keyboard; blur clears it so subsequent Tab entry uses native focus-visible. Other controls retain their standard outer keyboard outlines. Manual browser verification should check mouse/touch clicks, Tab entry, arrows, blur and re-entry, and the legend boundary.

## Difficulty and solved feedback
A labeled Easy/Hard mode selector beside the title defaults to Easy on load. The board goal and reference caption explicitly show whether matching the corner is required. Switching mode re-evaluates the current puzzle without resetting cubes/history; mode changes are disabled during animations and twists. Help explains both goals and that camera orientation does not affect success.

A persistent, prominent green Solved! banner above the model reports the completed mode/goal. It appears whenever an active puzzle meets that goal, after animations finish; it is not dependent on the latest status message and remains through camera movement. Reset/initial display of the solved shape suppresses celebration. New puzzle or the first player turn activates completion checking. Banner hides during a tentative twist or turn sequence and re-evaluates on cancellation, undo, rewind and mode change. It does not freeze play: further moves can make the goal unsolved again. Tests cover default Easy, wrong-corner all-blue acceptance/rejection, nonzero rejection in both modes, switching without puzzle mutation, banner visibility, reset suppression, solving via undo and persistence through camera orbit.

## Responsive mobile framing
For rendered canvas widths <=520 CSS pixels, `syncSceneLayout` uses a taller logical 800 × 1080 scene rather than scaling the desktop 800 × 600 composition. The reference sits in a reserved top strip (center 680,80; scale 40). Main-puzzle framing is horizontally centered and fits the remaining space from y=165 to H−24, with 20 logical pixels of side clearance. The default mobile view fills >85% of canvas width. Phone page/panel padding is reduced; phase numerals are larger relative to the model.

`scene.main` and `scene.reference` centralize render frames for drawing, reference hit testing and main-face unprojection. Fits use all eight full-cube corners to avoid zoom changing merely because the hole moves, plus currently animated face vertices to avoid clipping during twists. Camera rotations/turns can adjust the fitted scale. Responsive H is also used in pointer conversion; CSS preserves the backing canvas aspect ratio. ResizeObserver redraws when the canvas size changes, restoring desktop framing above the threshold. Desktop camera scale/positions are unchanged.

Tests simulate 320/375/430px widths: >85% model width at the default camera, correct picking/unprojection, mobile miniature orbit without puzzle changes, turn bounds at multiple camera/rotation angles, and reflow to desktop. These are DOM/geometry tests, not screenshots or physical-device testing. Manual QA should check phone portrait/landscape, resizing, actual finger targets, page scrolling, and the fixed arithmetic badge.

## Completed and outstanding tasks
- [x] Mathematical model, modular moves and reversible history.
- [x] Animated 3D renderer, labels, camera, reference and direct layer manipulation.
- [x] Face picking, drag-axis inference, live preview, quarter-turn commit and cancellation.
- [x] Remove signed layer-turn buttons; make twisting the default drag and camera orbit Shift-drag.
- [x] Automated move and gesture tests.
- [x] Expanded instructions in ? help dialog and fading signed arithmetic preview during drag.
- [x] Editor-reviewed control hierarchy: primary play toolbar, collapsed More, single status channel and cleaner header.
- [x] Easy/Hard goals, mode selector, explicit reference captions and prominent persistent solved banner.
- [x] Tight mobile framing with a top-strip reference, shared responsive render/picking transforms and resize handling.
- [ ] Real browser visual/interaction QA, especially gesture feel and mobile layout.
- [ ] Directional arrow hints, touch twist mode, save/share and difficulty refinement.
- [ ] Analyze state space/optimal solutions if useful.

## Testing and correctness criteria
Run `node games/modcube/test.cjs` at the workshop root or `node test.cjs` here. Passed: all 12 signed moves and inverses; four-turn position identity/color shift; twelve-turn identity; 100 scramble-inverse trials; occupancy, phase and coordinate invariants; noncommuting examples; solved-state criteria. Simulated control/animation tests cover scramble, undo, rewind, demo, reset, camera and keyboard. Gesture checks cover face picking, unprojected anchors, unmodified drag preview/commit, camera staying fixed during twists, inverse recovery, Escape, short drag cancellation, pointer cancellation and Shift-drag orbit without puzzle changes.

Help/preview tests verify modal open/close calls, cancellation when opening help, proportional badge opacity, full opacity at longer drags, arithmetic sign reversal, and cancellation hiding the badge without modifying puzzle state. These tests do not verify actual browser rendering or native dialog focus behavior. Manual QA: orbit and inspect seams/culling, drag different faces at different camera angles, reverse drag direction, cancel near origin/Escape, release outside canvas, check one turn/color increment per release, undo, confirm disabled controls during twists, verify Shift-drag and keyboard camera controls, inspect narrow layouts, check badge position/contrast/fade, and verify native dialog Escape/focus/scroll behavior. Cube picking follows approximate painter ordering during motion; inspect occlusion visually.

## Limitations and unresolved questions
Painter rendering has no depth buffer and can misorder faces during intersecting rotations. No physical-support/collision simulation: a rotating missing cube is a combinatorial mechanism, not necessarily buildable. No sticker orientation, optimal solver, guaranteed hard scrambles, saving, reload recovery or sharing. Camera is constrained yaw/pitch, not a full arcball. There is currently no keyboard-only layer-twisting control. Direct-twist axis inference near face centers/edge-on angles can be ambiguous; orbit the camera and grab a different face if inference is ambiguous. One gesture performs one quarter-turn. Color changes at commitment rather than being continuously interpolated.

## Run and deploy
Open `index.html` directly in a browser; no installation/server needed. Optional `python3 -m http.server 8000` from this directory where allowed. Copy directory contents into a static hosting root for independent deployment. Standalone repository: https://github.com/johncbowers/ModCube . GitHub Pages hosting has not been enabled as part of this source preparation. Browser QA is still outstanding. Keep this document current with source and distinguish tested logic from visually verified behavior.

## References
Logo reference: https://icerm.brown.edu/about/nsf/reports/2017Final.pdf (cover). Game rules above define this original puzzle; no external Rubik algorithm/library is used.
