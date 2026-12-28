# SPEC-004.3. CivilCraft Camera Navigation Following Autodesk Revit

- **ID:** SPEC-004.3
- **Date:** 2026-12-27
- **Status:** design (not implemented)
- **Scope:** CivilCraft host changes (`civilcraft-007/app/`, `civilcraft-007/devshell/site/assets/js/`)
- **Base:** `civilcraft-007` (CivilCraft 0.16/0.17, Apache-2.0)
- **Reference:** Autodesk Revit — default navigation settings ("About Navigating Views", "Zoom the View", "Change the Orientation of a Model", "SteeringWheels", "Revit Keyboard Shortcuts")

---

## 1. Goal

Bring **all camera operations** (rotate/orbit, pan, zoom, orientation, view history, pivot points), **constrained drawing with snap alignment**, and **element selection** in all CivilCraft views — 2D plan, 3D site view, profile, section, image/viewports — to the same keyboard and mouse combinations accepted by **Autodesk Revit by default**. A user coming from Revit should work in CivilCraft without retraining: middle button = pan, `Shift` + middle = orbit in 3D, wheel = zoom to cursor, `Ctrl` + middle = drag zoom, `ZR`/`ZE`/`ZO`/`ZP` = zoom commands, `Shift` while drawing = horizontal/vertical, `Tab` = cycling through overlapping elements and line chains.

## 2. Boundaries

**In scope:** "Revit" input profile (made the default for all built-in styles), mouse and keyboard bindings in 2D and 3D views, pivot point and "keep upright", zoom by region / 2× / by history, ViewCube, navigation bar and SteeringWheels, `Shift` orthogonality and snap alignment while drawing, element selection (pre-highlight, `Tab` cycling of overlaps and chains, window/crossing box), conflict resolution with existing hotkeys, help, and tests.

**Out of scope:** editing geometry and objects (selection, grip dragging, snapping [as object editing]), changing Revit's own settings, 3Dconnexion/SpaceMouse drivers (support only through the existing `app-devices*` layer), model Undo/Redo (camera history does not enter project Undo), export/printing.

---

## 3. Complete list of camera operations in Revit and keyboard + mouse combinations

Notation: **MMB** = middle mouse button (wheel, pressed), **LMB** / **RMB** = left / right mouse button, **wheel ↑ / ↓** = scroll forward (away) / backward (toward), "typed into the view" = two-letter code entered without `Enter`, with focus on the drawing area.

### 3.1. Basic mouse operations (common to 2D and 3D)

| No. | Operation | Combination | 2D | 3D | Behavior in Revit |
| --- | --- | --- | --- | --- | --- |
| 1 | **Pan** | **MMB + drag** (no modifiers) | ✅ | ✅ | Flat shift of the image in the screen plane; "hand" cursor. The primary navigation operation in Revit |
| 2 | **Zoom in / out to cursor** | **Mouse wheel ↑ / ↓** | ✅ | ✅ | ↑ zooms in, ↓ zooms out; **the zoom center is the point under the cursor** (position of the mouse pointer establishes the center of the zoom). Trackpad scrolling in Revit is hard-mapped to the wheel (zoom), not to pan |
| 3 | **Drag zoom (Zoom)** | **Ctrl + MMB + drag up / down** | ✅ | ✅ | Up = zoom in, down = zoom out; alternative to the wheel (documented in an Autodesk Support answer on navigation without a regular wheel) |
| 4 | **Orbit / rotate model (Orbit)** | **`Shift` + MMB + drag** | — | ✅ | Camera rotation around the pivot point; by default the center of all model geometry. With **Keep Scene Upright** enabled, horizontal movement rotates around the vertical Z axis, vertical movement changes the elevation angle |
| 5 | **Orbit around selection** | **Select object(s) → `Shift` + MMB + drag** | — | ✅ | If there is a selection before orbiting, the pivot is the bounding-box center of the selected elements rather than the whole model |
| 6 | **Explicit pivot point (Center / Pivot)** | In SteeringWheels: **hold `Ctrl` + click/drag** on the Orbit sector or on a model point while Orbit is active; or the **Center** sector | — | ✅ | Pivot set by clicking on geometry; persists until the next change |
| 7 | **Camera roll (Roll)** | In SteeringWheels: **Orbit sector + `Shift` + drag** with *Keep Scene Upright for Orbit Tool* disabled | — | ✅ | Rotation around the view axis (roll); with the option enabled, "up" is preserved |
| 8 | **Zoom to Fit** | **Double-click MMB** | ✅ | ✅ | Zoom and center to the maximum extents of visible elements in the current view; equivalent to `ZE`/`ZF`/`ZX` |
| 9 | **Navigation without a middle button (fallback)** | First **`Shift`**, then **RMB + drag**; in 3D **release `Shift`** while holding RMB | ✅ | ✅ | In 2D: `Shift` + RMB = Pan. In 3D (per Autodesk Support): `Shift` + RMB = Orbit, releasing `Shift` while RMB is held switches to Pan; RMB without `Shift` opens the context menu |
| 10 | **Zoom via context menu** | **RMB → Zoom In Region** (or **Zoom to Fit**) | ✅ | ✅ | Alternative to keys when there is no middle button |
| 11 | **Vertical shift / look / walk** | **Up/Down**, **Look**, **Walk** sectors of the navigation wheel (see §3.4) | — | ✅ | Up/Down — shift along Z; Look — rotate view direction without changing camera position; Walk — move at eye level |

### 3.2. Keyboard navigation commands (typed into the view, without `Enter`)

| Combination | Operation | 2D | 3D | Behavior |
| --- | --- | --- | --- | --- |
| `ZR` or `ZZ` | **Zoom In Region** | ✅ | ✅ | Two LMB clicks (or drag a box) define a rectangle; the view zooms to its extents |
| `ZE` or `ZF` or `ZX` | **Zoom to Fit** | ✅ | ✅ | Fit all visible elements of the current view (same as double-clicking MMB) |
| `ZA` | **Zoom All to Fit** | ✅ | ✅ | Fit elements in **all open views** simultaneously |
| `ZO` or `ZV` | **Zoom Out (2×)** | ✅ | ✅ | Halve the zoom scale (elements become half size) |
| `ZP` or `ZC` | **Previous Pan/Zoom** | ✅ | ✅ | Step one entry back in the pan/zoom history |
| *navigation bar button* | **Next Pan/Zoom** | ✅ | ✅ | Step forward in navigation history; no default keyboard shortcut in Revit |
| `ZS` | **Zoom Sheet Size** | ✅ | — | Show the sheet at print size according to view scale (sheets / 2D views with an assigned scale only) |
| `F8` or `Shift+W` | **SteeringWheels: show/hide** | ✅ | ✅ | Opens/closes the navigation wheel; `Esc` also closes it |
| `Esc` | Close wheel / cancel active navigation tool | ✅ | ✅ | Return to normal mode |
| `Ctrl+Tab` | Next open view | ✅ | ✅ | Cycle through open (including tiled/docked) views |
| `WT` / `WC` | Tile / cascade open views | ✅ | ✅ | Arrangement of view windows (auxiliary navigation between views) |
| `F5` | Refresh view | ✅ | ✅ | Redraw the current view |

> Revit's two-letter codes are entered **without pressing Enter**; case-insensitive. In Revit they can be reassigned in `File → Options → User Interface → Keyboard Shortcuts`.

### 3.3. ViewCube (3D orientation by mouse and keys)

| Operation | Combination | Behavior |
| --- | --- | --- |
| **Orient to face / edge / corner** | **LMB on a face, edge, or corner of the cube** | Instantly rotates the camera to the corresponding view (Top, Bottom, Front, Back, Left, Right, isometric) |
| **Free cube rotation** | **LMB + drag on the cube** | Continuous camera rotation; on release the cube snaps to the nearest face |
| **Home view (Home)** | **Home button on ViewCube** or **`Home` key** when the cube has focus | Return to default isometric + fit model |
| **"Orient to" menu** | **RMB on ViewCube → Orient to →** view / Home | Choose orientation from a list (including Top/Front/Isometric/Home) |
| **Face selection by keyboard** | **Arrow keys ← → ↑ ↓** on the cube, `Enter` to apply, `Shift+←/→` quarter turn | Mouse-free way to set orientation |

### 3.4. SteeringWheels (navigation wheel)

**Invocation:** `F8` or `Shift+W` (button on the navigation bar); close with `Esc`, `F8`, `Shift+W`, or the X on the wheel.

**While the wheel is active, mouse shortcuts work:** MMB + drag = **Pan**, wheel = **Zoom to cursor**, `Shift` + MMB + drag = **Orbit** (3D).

| Wheel sector | Combination | Operation |
| --- | --- | --- |
| **Zoom** | LMB on sector + drag up/down | Zoom the current view |
| **Rewind** | LMB on sector + drag left/right | Back/forward through recent view history |
| **Pan** | LMB on sector + drag | Pan (2D and 3D) |
| **Orbit** (3D) | LMB on sector + drag | Rotate around the pivot point |
| **Orbit + pivot** | `Ctrl` + click/drag while Orbit is active | Move the pivot to the selected point of the model |
| **Orbit + roll** | `Shift` + drag while Orbit is active (if *Keep Scene Upright* is off) | Roll around the view axis |
| **Center** (3D) | LMB on sector, then click on the model | Set a new view center / pivot point |
| **Up/Down** (3D) | LMB on sector + drag | Shift along the Z axis |
| **Look** (3D) | LMB on sector + drag | Rotate view direction with stationary camera |
| **Walk** (3D) | LMB on sector + drag | Move through the model as if walking |
| **Wheel settings** | **RMB on wheel → Options** | Enable/disable *Keep Scene Upright for Orbit Tool*; switch Full / Mini / Big Wheel |

### 3.5. Navigation bar and other controls

- **Navigation Bar** contains buttons: *Zoom In Region*, *Zoom Out (2×)*, *Zoom to Fit*, *Previous Pan/Zoom*, *Next Pan/Zoom*, *SteeringWheels*, plus in 3D a navigation mode switch (2D / Orbit / Walk / Fly for a 3D mouse).
- **Section Box** (3D): dragging faces/handles of the section box changes the visible region of the model (not required in ТЗ-007, noted as an adjacent feature).
- **3Dconnexion SpaceMouse**: 2D / Orbit / Fly / Object / Walk modes, buttons defined by the driver; CivilCraft already has an `app-devices*` layer that should invoke the same camera bindings.

### 3.6. Drawing: `Shift` constraint and snap alignment (Revit style)

With a drawing tool active (line, polyline, feature line, alignment, wall/contour, etc.), the point where the next vertex is placed is determined by a combination of modifiers and snaps:

| Combination | Operation | Behavior in Revit |
| --- | --- | --- |
| **`Shift` (hold) + mouse movement + LMB** | **Force Horizontal and Vertical** (orthogonal constraint) | The next segment is forced horizontal or vertical (0° / 90°); direction is chosen by the predominant cursor offset from the previous point; the constraint is "soft": releasing `Shift` immediately restores free direction. For arcs: chords of 3-point arcs, radii, and ellipse axes are constrained to 45° multiples, 2-/3-point arcs to 90°/180°/270° |
| **Auto-direction with Snaps enabled** | **Horizontal / Vertical snap** | When the cursor approaches a horizontal or vertical direction from the previous point, Revit itself shows a dashed guide and snaps the segment to 0°/90° even without `Shift` |
| **Approaching the extension of an existing line / a point on its axis** | **Snap Colinear / alignment snapping (alignment guidelines)** | A dashed alignment guide appears (along X or Y from an existing vertex, segment endpoint/midpoint, point, or edge), and the new point snaps to that axis; the status bar names the snap type. Interaction with `Shift`: the point lies at the intersection of the orthogonal axis from the previous point and the alignment guide |
| **Near an existing line** | **Snap to Line / Midpoint / Endpoint / Intersection / Perpendicular / Parallel / Tangent / Center / Quadrant / Nearest / Work Plane Grid** | Standard object snaps; priority and prompt shown in the status bar and tooltip |
| **`Tab` / `Shift+Tab` while drawing** | **Cycle through snaps** | Sequentially cycles through available snap candidates at this point (endpoint, midpoint, alignment, intersection…), `Shift+Tab` in reverse; `Esc` cancels drawing |
| **One-key snap overrides** | `SO` — snaps off; `SE` — endpoints; `SM` — midpoints; `SN` — nearest; `SW` — work plane grid; `SQ` — quadrants; `SI` — intersections; `SC` — arc centers; `SP` — perpendicular; `ST` — tangent; `SX` — survey points; `SR` — remote objects; `S2` — midpoint between two points; `SZ` — close contour; `SS` — clear override; `PC` — point cloud | Entered without `Enter` during a command, affects the next point selection (*Manage → Snaps* dialog) |
| **`Alt` (CivilCraft)** | Temporary snaps disable | Kept as compatible CivilCraft behavior, but in the Revit profile `SO` is the primary snap toggle |

### 3.7. Element selection in Revit style (including Tab cycling of lines)

| Combination | Operation | Behavior in Revit |
| --- | --- | --- |
| **Hover (no click)** | **Pre-highlight** | The element under the cursor is highlighted with a thicker line; the status bar shows its description (category / type / name), and after a delay a tooltip appears near the cursor |
| **LMB on an element** | Select element | The selected element is colored with the selection color; selection count shown in the status bar; selection is synchronized across all open views |
| **`Ctrl` + LMB** | Add to selection | Adds the element without clearing already selected ones (while `Ctrl` **is not** held when pressing `Tab`, see below); `Ctrl`+click on empty space **preserves** the current selection |
| **`Shift` + LMB** | Remove from selection | Removes the element from the set; `Shift`+click on empty space **preserves** the current selection |
| **`Tab` when hovering over an intersection/overlap** | **Cycle candidates (Tab Selection)** | Each `Tab` press moves the highlight to the next element under the cursor (including lines crossing each other and elements of overlaid views); status bar updates with the current candidate's name; **LMB selects precisely the highlighted candidate** |
| **`Shift+Tab`** | Reverse cycle | Same, in reverse candidate order |
| **`Tab` along a chain of connected lines/contours** | **Chain selection** | First `Tab` highlights the nearest connected line (or the portion of the chain from the already selected first element to the hovered last one), second `Tab` — **the entire connected chain**; LMB selects the whole highlighted chain in one action |
| **LMB + drag left to right** | **Window selection (enclosing)** | Box with a **solid** border; selects only elements **entirely** inside the rectangle |
| **LMB + drag right to left** | **Crossing selection** | Box with a **dashed** border; selects elements inside the box **and any that cross its boundary** |
| **`Ctrl` + LMB + drag box** | Add by box | Adds all elements (and survey points) caught by the box to the existing selection without clearing it |
| **`Shift` + LMB + drag box** | Remove by box | Removes all elements caught by the box from the selection, leaving the rest |
| **LMB + drag a selected element** | **Move (move selection)** | Moves the **entire** selection (including all selected lines/contours); one Undo step for the whole move; a click without movement still selects the element |
| **Move / Copy command** | Move/copy selection | When multiple lines are selected, base point and insertion point apply to all selected elements in one operation (copy repeats until `Enter`/`Esc`) |
| **`Esc`** | Clear selection / exit Modify | Clears the selected set or finishes the active tool |
| **RMB on a highlighted element** | Select and open context menu | The element becomes selected, then its context menu opens |
| **`Ctrl+A`** | Select all elements in view | Selects all selectable elements of the current view |
| **`Ctrl+←`** | Reselect previous set | Restores the last cleared selection set |
| **Hover/selection in 3D** | Selection by face/edge | *Select elements by face* option determines whether selection is by face or only by edge; highlight and `Tab` cycling work the same way |

---

## 4. Current state of `civilcraft-007` and discrepancies with Revit

| Operation | Current CivilCraft | File | Required by Revit |
| --- | --- | --- | --- |
| Pan in 2D | MMB **or RMB** + drag; also **LMB on empty space** and **`Space` + LMB**; option `rightEnter` makes RMB act as "Enter" | `app/pointer-ui.js:44-45,80-81`, `app/input-mouse.js:23`, `app/input-civilcraft.js:291` | Only **MMB + drag**; LMB on empty space = selection box, RMB = context menu, `Space`+LMB does not pan |
| Pan in 3D | **LMB or MMB = Orbit**, `Shift` + LMB/MMB **or RMB = Pan** — **inverted relative to Revit** | `app/site-view3d.js:16,655-668,703`, `app/input-civilcraft.js:291,335,360` | **MMB = Pan**, **`Shift` + MMB = Orbit**; fallback via `Shift` + RMB (see §3.1, item 9) |
| Mouse wheel | In 2D zoom to cursor, but when trackpad is detected (`PadDetector`) scrolling **pans**; in 3D two-finger swipe **orbits**, `Shift`+swipe pans | `app/pointer-ui.js:126-132`, `app/site-view3d.js:723-742`, `app/wheel-pad.js`, setting `wheelZoom` | Wheel/scrolling **always zooms to cursor** in 2D and 3D, without switching to pan/orbit |
| `Ctrl` + MMB + drag | Not implemented | — | **Zoom** up/down |
| Double-click MMB | Not implemented | — | **Zoom to Fit** |
| Orbit around selection / pivot | `camera.orbit(dx,dy,pivot)` supports pivot but is called without it; user cannot set a pivot | `app/camera.js:99-126`, `app/site-view3d.js:703` | Pivot = selection center (or geometry center); `Center` / `Ctrl`+click sets point manually |
| Keep Scene Upright / Roll | `camera.up` exists for photo roll, but `orbit()` resets it (`this.up = null`); no roll operation | `app/camera.js:104` | Keep Z "up" during orbit; roll when the flag is off |
| `ZR`/`ZZ`, `ZE`/`ZF`/`ZX`, `ZA`, `ZO`/`ZV`, `ZP`/`ZC`, `ZS` | None; "fit all" = single key `F`, zoom `+`/`-` | `app/keys-ui.js:63-71`, `app/input-civilcraft.js:199` | Full set of two-letter commands without `Enter` + Pan/Zoom history |
| Pan/Zoom history (Previous/Next) | None | — | View stack, `ZP`/`ZC` and Next button |
| ViewCube | Click on face/edge/corner, drag, Home, arrows+Enter exist; **no RMB → Orient to**, `contextmenu` suppressed | `app/viewcube.js:82,959,983`, `app/viewcube-camera.js` | Add *Orient to* menu and make Home = "isometric + fit" |
| SteeringWheels / navigation bar | None; `F8`, `Shift+W` are free | — | `F8` / `Shift+W`, sectors Zoom/Rewind/Pan/Orbit/Center/Up-Down/Look/Walk |
| Arrow keys | Pan in 2D, orbit in 3D (`Shift`+arrows pan) | `app/keys-ui.js:66-71`, `app/site-view3d.js:755-759` | In Revit profile not assigned to camera (arrows do not control camera in Revit) |
| `Space` + drag | 2D pan | `app/pointer-ui.js:45` | Not used for camera |
| Input profiles | `civilcraft` / `drafting` / `ribbon`, `orbit3d` differ | `app/input-civilcraft.js:287-362` | Unified camera combos across all styles + new `revit` profile |
| `Shift` while drawing | Not implemented: `Shift` + LMB in `select` adds a point to the selection; while drawing the modifier does not constrain direction | `app/pointer-ui.js:61`, `app/pick-ui.js:54-120` | `Shift` forces horizontal/vertical (0°/90°), for arcs 45°/90° multiples |
| Snap alignment and snap cycling | Has vertex/segment/perpendicular/near snaps and `Alt` (disable); **no** X/Y alignment guides, colinearity/parallelism, auto-horizontal/vertical, or `Tab` snap cycling | `app/snap.js`, `app/pick-ui.js:21-35`, `app/pointer-ui.js:73-78` | Dashed alignment guides, auto 0°/90°, `Tab`/`Shift+Tab` snap cycling, one-key `S*` overrides |
| Pre-highlight and `Tab` element cycling | `pickAt(s)` returns only **one** best candidate; no candidate list, `Tab` cycle, chain selection, or candidate description in status bar | `app/pick-ui.js:262-298`, `app/civilcraft.js:1520` | Pre-highlight + description in status bar, `Tab`/`Shift+Tab` over overlaps and chains, LMB selects highlighted candidate |
| Selection box modes | `Shift` + LMB-drag gives window/crossing/lasso **only for survey points**; elements (lines, contours, alignment) cannot be selected by box | `app/pointer-ui.js:59-61,80-82`, `app/pick-ui.js:164-203` | LMB-drag left to right = enclosing box, right to left = crossing; selection of elements of all types; `Ctrl`+LMB adds, `Shift`+LMB removes |

---

## 5. Required implementation

### 5.1. "Revit" input profile and unified settings

1. In `app/input-mouse.js` and `app/input-civilcraft.js`, add a built-in **`revit`** camera mode and make it the **default behavior** for all three styles (`civilcraft`, `drafting`, `ribbon`). Profile parameters:
   - `pan2d: ['middle']` (RMB does not pan);
   - `orbit3d: { left: 'none', middle: 'pan', right: 'none' }`, `shiftMiddle: 'orbit'`, `ctrlMiddle: 'zoom'`;
   - `wheelAlwaysZoom: true` (wheel and scrolling always zoom to cursor, `PadDetector` disabled for navigation);
   - `leftEmptyDrag: 'select-box'` (LMB on empty space draws a selection box, not pan);
   - `spacePan: false`, `arrowCamera: false`, `doubleMiddle: 'zoom-fit'`.
2. Add a toggle in **Settings**: **Navigation: Revit (default) / Legacy CivilCraft** for users who need the previous mode; the choice is persisted in app settings. *Keep Scene Upright*, wheel speed, and scroll direction remain available.
3. Bring `window.ccViews` (`app/site-view3d.js:746`) and `app-devices*` / `app-devices-ui.js` to the same unified camera command adapter: `pan(dx,dy)`, `orbit(dx,dy)`, `zoom(f,x,y)`, `fit()`, `zoomRegion()`, `zoomPrev()`, `zoomNext()`, `setPivot(point)`.

### 5.2. 2D views (`app/pointer-ui.js`, `app/view.js`, `app/profile-view.js`, `app/section-view.js`, `app/pit-view.js`, `app/viewimage.js`)

- MMB + drag → `view.panBy`; remove panning by RMB, by `Space`+LMB, and by LMB on empty space (LMB+`Shift` = selection box, as in CivilCraft today).
- Wheel → always `view.zoomAt(s.x, s.y, factor)` to cursor; `Ctrl` + MMB + vertical drag → same zoom.
- Double-click MMB → `view.fit()`.
- `ZR`/`ZZ` → interactive rectangle definition by two clicks/drag and `view.zoomToRegion(rect)`.
- `ZO`/`ZV` → `view.zoomAt(view.w/2, view.h/2, 2)`; `ZE`/`ZF`/`ZX` → `view.fit()`; `ZA` → `fit()` for all open views; `ZS` → sheet scale (for views with an assigned scale); `ZP`/`ZC` and Next → history navigation.
- Apply the same bindings to all 2D viewports, including profile, section, and multi-viewports (`app/viewports-civilcraft.js`).

### 5.3. 3D view (`app/site-view3d.js`, `app/camera.js`, `app/viewcube.js`, `app/viewcube-camera.js`)

- Invert the buttons in `site-view3d.js:655-668,703`: **MMB = `cam.pan`**, **`Shift` + MMB = `cam.orbit`**, **`Ctrl` + MMB + drag = `cam.zoomAt`**; LMB and RMB do not control the camera by default (LMB = selection/pick, RMB = context menu). Fallback without MMB: `Shift` + RMB → orbit in 3D, releasing `Shift` while RMB is held → pan.
- Wheel → always `cam.zoomAt(k, p.x, p.y)` to cursor (remove the `looksLikePad` → orbit/pan branch for the Revit mode).
- Pivot: at orbit start take `pivot` = bounding-box center of selected elements, otherwise bounding-box center of the whole model/scene; pass `pivot` to `Camera.orbit(dx, dy, pivot)`; add an explicit `setPivot(point)` command (Center / `Ctrl`+click with Orbit active) and reset on selection/view change.
- In `Camera.orbit`, do not reset `this.up` when *Keep Scene Upright* is enabled; add `roll(angle)` and `look`, `upDown`, `walk` modes for SteeringWheels sectors.
- In `viewcube.js`, add **RMB → "Orient to" menu** (Top, Bottom, Front, Back, Left, Right, Isometric, Home) instead of suppressing `contextmenu`; Home button and `Home` call `standard('iso')` + `fit()`.
- Camera history: stack of `{eye, target, fov, persp, up}` states on each completed operation (pan/orbit/zoom/fit/region/ViewCube) with bounded depth (e.g. 50), recorded at gesture/command completion rather than on every `pointermove`; `ZP`/`ZC` = step back, Next button = step forward; a new action after an undo truncates the stack "tail". Camera history **does not enter project Undo/Redo**.

### 5.4. Keyboard and conflict resolution (`app/keys-ui.js`, `app/input-civilcraft.js`)

- Add a two-letter `Z*` command buffer (~600 ms input window, case-insensitive, only with focus on a graphical view and outside input fields/dialogs): `ZR`, `ZZ`, `ZE`, `ZF`, `ZX`, `ZA`, `ZO`, `ZV`, `ZP`, `ZC`, `ZS`. Also add these codes to the `typed` dictionary of the `drafting` style (`app/input-civilcraft.js:315-334`), so they work via the command line too.
- Rebind/remove conflicting single keys in Revit mode:
  - `F` ("fit all") → replaced by `ZE`/`ZF`/double-click MMB; double `F` may remain an alias, but docs should state canonical `ZE`;
  - `+`/`=`, `-`/`_`, and arrows stop being camera keys (they do not control the camera in Revit);
  - `Z` is unused in current bindings — use as prefix of the `Z*` buffer;
  - `F8` and `Shift+W` are free — assign to SteeringWheels;
  - `Home` — ViewCube Home view;
  - `Ctrl+Tab` — reconcile with shell switching of open views, do not intercept during IME/text input;
  - single-letter tool keys (`V`, `D`, `M`, `E`, `A`, `G`, `P`, `R`, `B`, `O`, `L`, `X`, `I`, `C`) are unchanged, but the `Z*` buffer has priority when the first letter typed is `Z`.
- `Esc` closes SteeringWheels / cancels `ZR` before resetting the tool and selection.

### 5.5. SteeringWheels and navigation bar

- Implement a compact navigation wheel (Full/Mini following Revit) with sectors from §3.4 and the button bar from §3.5 on the right side of the view; `F8` / `Shift+W` = show/hide.
- For sectors not present in CivilCraft (`Walk`, `Fly`), implementation via existing `look`/`upDown` commands is acceptable with a note in help; **Pan, Zoom, Rewind, Orbit, Center, Up/Down, Look** are mandatory.
- Navigation bar and SteeringWheels are mounted **inside the plan area** (`[data-plan]`), not at the app root, and shifted downward in CSS (`top: 5.5rem` / `9rem`) so they are not covered by the ribbon; the controller is created in `civilcraft.js` after `fitAll` initialization (otherwise TDZ).
- Update tooltips/status bar and help pages (`app/help/revit-navigation.md`, `app/help/*`, `lang/en.json`) for the Revit combinations.

### 5.6. Drawing: `Shift` orthogonality and snap alignment (`app/snap.js`, `app/pick-ui.js`, `app/pointer-ui.js`, `app/draft-ui.js`)

1. In `app/snap.js`, add DOM-free functions:
   - `constrainOrtho(from, to, axis)` — with `Shift`, projects the point onto a horizontal (`y = from.y`) or vertical (`x = from.x`) direction by predominant offset; for arcs/ellipses, constrains angles to 45°/90° multiples;
   - `alignmentGuides(world, from, targets, tol)` — alignment candidates along X/Y from existing vertices, segment endpoints/midpoints, and survey points; returns intersections of the alignment axis with the ray from `from` plus a guide description;
   - `autoOrtho(from, to, tol)` — auto-snap to 0°/90° when the direction is close (as in Revit with Snaps enabled);
   - `cycleSnapCandidates(candidates, dir)` — cycling snap candidates by `Tab`/`Shift+Tab`.
2. In `app/pick-ui.js`: extend `snapHere` with alignment and auto-ortho candidates; when `Shift` is active in drawing mode, apply `constrainOrtho` to `ST.cursor` and to the point in `click()` so that preview and committed vertex coincide; `Alt` still disables snaps; `Tab` switches the active candidate and shows it in the status bar.
3. In `app/draft-ui.js`: draw dashed alignment guides and the ortho ray from the last point, plus the snap type label near the cursor and in the status bar.
4. In `app/keys-ui.js`: add one-key overrides `SO/SE/SM/SN/SW/SQ/SI/SC/SP/ST/SX/SR/S2/SZ/SS/PC` (buffer without `Enter`, only with a drawing tool active), not conflicting with single-letter tool keys since all start with `S` or `P` + a second letter; `Tab`/`Shift+Tab` during drawing cycles snaps, not elements.
5. **Continuous line drawing (clarification, 2026-12-28):** snapping to the endpoint/vertex of an existing line takes priority over auto-ortho and guides (without `Shift`), so that a new line starts exactly at the previous line's endpoint. In `app/drawing-ui.js`, the `dw-line` tool leaves the endpoint of each completed line in `ST.draft`, so **one click** both finishes the previous line and starts the next from the same point (no repeated click in the same place required).

### 5.7. Revit-style element selection and Tab line cycling (`app/pick-ui.js`, `app/pointer-ui.js`, `app/keys-ui.js`)

1. In `app/pick-ui.js`, extract a DOM-free core `pickCandidates(s)` based on the existing `pickAt(s)`: return **all** candidates under the cursor in deterministic order (by type and distance), including crossing/coincident lines, contours, alignment, feature lines, pad/parcel, pipe, structure, GIS, and survey points. `pickAt(s)` remains the special case `pickCandidates(s)[0]` for Legacy mode and add-ons.
2. Add `buildChain` / `chainCandidates(cand, selected, s)`: build a chain of connected lines (feature lines, pad/parcel boundaries, drawing segments) through shared endpoints; if a first element is already selected, return the **portion of the chain** from it to the hovered element, otherwise **the entire chain**. A `kind: 'chain'` candidate is placed **first** in the stable candidate list when cursor speed is ≤8 px, so that already the **first `Tab`** over a line in a chain pre-highlights the whole chain (or the portion from the selected element) for selection, and LMB selects all its elements (`keys` / `ids`).
3. `ST.tabPick = { candidates, index, key, s }` — Tab cycling state: on hover and `Tab` (or `Shift+Tab`), the index shifts, the current candidate is highlighted, and its description goes to the status bar; **LMB selects the highlighted candidate** (or whole chain), `Esc` resets cycling, cursor movement of >8 px clears the candidate list. Do not hold `Ctrl` during `Tab` (per Revit rule).
4. Pre-highlight: on hover in `select`, highlight the current candidate (including Tab-selected), show the description in the status bar and a tooltip; RMB on a highlighted element selects it first, then opens the context menu.
5. Selection box: in the Revit profile **LMB + drag left to right** = enclosing box (solid border, fully inside only), **right to left** = crossing (dashed border, everything inside and crossing the border); selection works for elements of all supported types as well as survey points. Modifier mode (`selectionMode` + `mergeSelection` in `app/revit-select.js`): normal click/box **replaces** the set, **`Ctrl`+click / `Ctrl`+box adds** to the set without duplicates (including a Tab-highlighted chain), **`Shift`+click / `Shift`+box removes** from the set; `Ctrl`/`Shift`+click on empty space does not clear the selection. `Ctrl+A` selects all, `Ctrl+←` restores the previous set, `Esc` clears. All selected elements are highlighted **green** in `app/overlay-ui.js` (Tab pre-highlight **blue**), and `pickIds()` in `app/civilcraft.js` publishes the full `ST.revitSelected` set through `cc-pick`, so the shell's selection counter shows the actual number of selected lines rather than "Nothing selected" / "1 selected".
6. Also, `Space`-toggled lasso mode in the Revit profile does not interfere with normal box dragging; the existing lasso tool (`Shift` + curved box) remains available in the Legacy profile.
7. The bottom status bar displays **one** selection message — the left one (`[data-ws-selection]` of the shell), which shows the actual count of selected elements of the Revit selection (`ST.revitSelected`); CivilCraft's right-hand message area (`data-status`) does not duplicate the selection count ("Selected N elements" / "Nothing selected"). See §5.13.

### 5.8. Zoom direction (clarification, 2026-12-27)

In 2D, `PlanView.zoomAt(sx, sy, f)` with `f > 1` **zooms in** (more pixels per unit), while in 3D, `Camera.zoomAt(factor, …)` with `factor < 1` **zooms in** (shorter distance to target). The shared wheel factor `wheelZoomFactor` in `app/revit-core.js` uses the 2D convention: **scroll up (`deltaY < 0`) gives `> 1` = zoom in**, down gives `< 1` = zoom out; the 3D call uses the reciprocal `1 / wheelZoomFactor`.

The requirement applies to all zoom methods and is verified by a test:
- wheel / smooth scroll up → zoom in to cursor, down → zoom out (2D and 3D);
- `Ctrl` + MMB + drag **up** → zoom in, down → zoom out (`pointer-ui.js` in 2D and `site-view3d.js` in 3D);
- **Zoom** sector in SteeringWheels: up → zoom in, down → zoom out.

### 5.9. Build and runtime errors are ALWAYS visible on screen (2026-12-27)

Build and application must not silently deliver a half-working version:

1. **Build (`scripts/build-desktop.mjs`):** after copying/renaming modules, every `.js` is checked as an **ES module** (`node --input-type=module --check`). Plain `node --check file.js` for `.js` without `"type": "module"` parses the file as CommonJS and misses ESM errors (e.g. duplicate `const` declaration), which caused the page to silently fail to load. On any syntax error the build **aborts** with the filename and error text.
2. **Startup (desktop `index.html`, `devshell/index.html`):** the page embeds a permanent `error` interceptor (including module load and syntax errors) and `unhandledrejection` that shows a red banner over the window with the error text, file, and line, and also logs to the console. The banner can be dismissed by click; there should be no errors in normal operation, but when they occur they must be immediately visible without digging through logs.
3. The desktop build carries the **Navigation profile** and **Mouse** blocks from the checkout into the installed Studio's `index.html`, and `scripts/debug.sh` closes third-party Studio instances before starting, to avoid single-instance handover to an old version of CivilCraft.

### 5.10. Panning only with the middle button held (clarification, 2026-12-27)

In the Revit profile **the only primary view-shift operation is dragging with the middle mouse button held (MMB)**, without modifiers. This applies to all 2D views and the 3D site view.

- `MMB + drag` → pan ("hand" cursor); `Shift + MMB` in 3D → orbit, `Ctrl + MMB` → zoom.
- **LMB + drag** never pans under any tool: in `Select` mode it is a selection box (enclosing/crossing), with a drawing tool active it is a no-op (no `maybe → pan`).
- **`Space` + LMB** and **RMB + drag** do not pan; RMB opens the context menu (on a highlighted element it selects it first).
- The fallback for no middle button is kept separately and explicitly described in §3.1 item 9: `Shift` + RMB (pan in 2D; orbit in 3D switching to pan when `Shift` is released). It does not waive the requirement for a normal mouse with MMB.
- The Legacy profile retains previous behavior (LMB on empty space and `Space`+LMB may pan).
- In WebKitGTK/GTK, pressing MMB starts system autoscroll and may swallow the drag: in the Revit profile the `pointerdown`, `mousedown`, and `auxclick` handlers for button 1 must call `preventDefault()` so that the gesture reaches `pointermove` and shifts `PlanView.panBy` / `Camera.pan`. Verification is performed on a real desktop window.

### 5.11. Tab selection of a line chain (clarification, 2026-12-27)

In `Select` mode, the `Tab` cycling order when hovering a line/contour is fixed (as in Revit, see §3.7):

1. A `kind: 'chain'` candidate with the full `ids` and `keys` list is inserted **at the beginning** of the stable `pickCandidates(s)` list, so that already the **first `Tab`** (`cycleTab` with `index = -1`) over a line in a chain pre-highlights **the entire connected chain** of lines sharing endpoints (`buildChain` over `revitEdges()`); if the first element of the chain was already selected, the **portion of the chain** from the selected element to the hovered one is highlighted (as in Revit).
2. `ST.revitHover` receives the highlighted candidate, and `app/overlay-ui.js` draws **all** elements of `ST.revitHover.keys` with a thicker pre-highlight line (not just one segment).
3. `Shift+Tab` traverses the same list in reverse; the candidate list is stable between presses at an unchanged cursor position (≤8 px), cursor movement resets cycling.
4. **LMB** selects the highlighted candidate; for `kind: 'chain'`, all `ids` of the chain are written to `ST.sel`, `ST.revitChain`, and `ST.revitSelected = keys`, after which the entire chain is highlighted and available for further actions. `Ctrl`+click / `Ctrl`+box add elements to the set, `Shift` removes.

### 5.12. Shortcuts are keyboard-layout independent (2026-12-27)

All English letter combinations of CivilCraft and the Revit profile must work under **any** active layout (including Russian). The letter source is the physical key code `KeyboardEvent.code` (`KeyZ` → `z`, `KeyE` → `e`, `KeyW` → `w`, …), not `KeyboardEvent.key`, which contains Cyrillic in the Russian layout (`я`, `у`, `ц`, …). The `layoutKey(e)` handler in `app/revit-core.js` returns the Latin letter from `e.code`, falling back to `e.key` for synthetic events.

Requirement: two-letter commands `ZR/ZZ/ZE/ZF/ZX/ZA/ZO/ZV/ZP/ZC/ZS` and `SO…/PC`, `F8`, `Shift+W`, `Ctrl+Z/Y/S/O/P/V/A/D/C/X`, single-letter tool keys (`V`, `D`, `M`, `E`, `A`, `G`, `P`, `R`, `B`, `O`, `L`, `X`, `I`, `C`). Text entry in fields, dialogs, and the command line continues to use `e.key` and is unaffected.

### 5.13. Moving selected elements in Revit style (clarification, 2026-12-28)

1. In the Revit profile, **LMB + dragging any element of the current selection** moves the **entire selection** (`ST.revitSelected`) by the same vector `(dx, dy)` in world coordinates: lines/contours (feature lines, including drawn shapes), pads, parcels, alignments, and point network structures. Unselected elements are unchanged.
2. Dragging starts only after exceeding the movement threshold (`slack`); releasing LMB without movement performs a normal click-selection, not a move. Dragging with `Ctrl`/`Shift` does not start a move — it is an add/remove box (see §5.7 item 5).
3. During dragging, a preview of the shifted geometry is shown; on LMB release, the base coordinates are restored and **one Undo step** (`Project.change`) is applied, moving all selected objects. An empty shift `(0, 0)` creates no Undo step.
4. **Move** (`dw-move`) and **Copy** (`dw-copy`) commands with multiple selected drawn shapes (`ST.revitSelected`) operate on the whole selection: base point and insertion point are specified once, then all shapes are moved (or copied with new ids) in one Undo step; with `Copy`, the command keeps copying until `Enter`/`Esc`.
5. Selection and moving do not emit duplicate messages to the right-hand part of the status bar: the selected element count is shown by the left shell label (`[data-ws-selection]`), which receives `selection` from `revitSelected` in `app/workspace-civilcraft.js`; `app/civilcraft.js` publishes `revitSelected` to `window.civilcraft` and `cc-pick`.

---

## 6. Limits and protection

- Bindings are active only with focus on a graphical view; text entry in dialogs, the Properties panel, the command line, and IME is not intercepted.
- The middle button on emulated systems (trackpad, VM) works through the same `pointerdown` handlers; without MMB, the `Shift`+RMB fallback and SteeringWheels are available.
- Camera history is stored only in session memory (not saved in `.civilcraft`, not part of model Undo, cleared when the project is closed).
- Changing the camera must not mark the project as modified and must not trigger TIN/geometry recomputation — only redraw and recomputation of pixel tolerances.
- Support stays within browser events (`pointer*` + `wheel`, `passive: false` only on the view canvas); `preventDefault` is not set on RMB outside navigation, to preserve the context menu.

---

## 7. Acceptance criteria

1. In 2D and 3D, **MMB + drag** pans the view; **LMB on empty space** does not pan; **RMB** opens the context menu.
2. **Mouse wheel** always zooms to the cursor position in 2D and 3D, including trackpad/smooth scrolling; `Ctrl` + MMB + drag zooms up/down.
3. In 3D, **`Shift` + MMB + drag** rotates the camera; without `Shift`, MMB pans; with an object selected the pivot is the selection center, otherwise the geometry center; Z stays "up".
4. **Double-click MMB** and `ZE`/`ZF`/`ZX` fit all; `ZR`/`ZZ` zoom to the specified box; `ZO`/`ZV` halve the zoom; `ZA` fits all open views; `ZS` works for a sheet.
5. `ZP`/`ZC` and the Next button traverse Pan/Zoom history forward/back without writing to project Undo.
6. `F8` / `Shift+W` open and close SteeringWheels; Zoom, Rewind, Pan, Orbit, Center, Up/Down, Look sectors work; `Esc` closes the wheel; `Ctrl`+click sets the pivot point.
7. ViewCube: click on face/edge/corner, drag, Home, and **RMB → Orient to** set the orientation.
8. Without a middle button, `Shift` + RMB provides pan (2D) / orbit (3D) with switching on `Shift` release in 3D.
9. While drawing, holding **`Shift`** makes the next segment strictly horizontal or vertical (for arcs, 45°/90° multiples); preview and committed vertex coincide; `Tab`/`Shift+Tab` cycles snap candidates, and `SO` temporarily disables snaps.
10. **Snap alignment**: approaching the axis of an existing point/segment shows a dashed guide and snaps the point to alignment; auto-horizontal/vertical works; snap type is reported in the status bar.
11. **Selection**: hover highlights an element and gives its description in the status bar; **`Tab`** cycles overlapping elements (including lines), `Shift+Tab` in reverse, **LMB selects the highlighted one**; the first `Tab` over a line in a chain immediately pre-highlights the whole connected chain (or the portion from an already selected element), and LMB selects it entirely; `Ctrl`+LMB adds, `Shift`+LMB removes.
12. **Box and modifiers**: LMB-drag left to right selects only elements entirely inside (solid box), right to left — inside and crossing the border (dashed); `Ctrl`+click/`Ctrl`+box adds to selection, `Shift`+click/`Shift`+box removes, click with a modifier on empty space preserves selection; `Esc` clears selection.
13. The Revit / Legacy toggle preserves previous behavior; regression: 27 add-ons, ТЗ-003, ТЗ-004.01, ТЗ-004.02, desktop build, all built-in input styles (`civilcraft`, `drafting`, `ribbon`).
14. Help and status-bar tooltips match the actual combinations.
15. **Zoom direction:** wheel up, `Ctrl`+MMB up, and Zoom sector up zoom in; down zooms out — in 2D and 3D (see §5.8).
16. **Error visibility:** any build error aborts the build with file and line; any JS load/runtime error or rejected Promise is displayed on screen in a red banner in desktop and devshell (see §5.9).
17. **MMB-only panning:** view shifting occurs only while the middle button is held; MMB system autoscroll is suppressed; LMB, `Space`+LMB, and RMB do not shift the view (except the `Shift`+RMB fallback when there is no MMB), see §5.10.
18. **Tab chain:** the first `Tab` over a line in a chain pre-highlights the whole connected chain (or the portion from an already selected element), `Shift+Tab` in reverse, LMB selects the highlighted chain entirely, see §5.11.
19. **Layout:** all English combinations and two-letter commands work under Russian and any other layout via `e.code`, without breaking text entry, see §5.12.
20. **Continuous line drawing:** clicking the endpoint of the previous line finishes it and immediately starts the next from the same point; clicking the endpoint of an existing line starts a new line from that endpoint; `Ctrl`+click and `Ctrl`+box add elements to the selection, see §5.6 item 5 and §5.7 item 5.
21. **Moving selection:** dragging any selected element (including selected lines/chain) moves all selected elements in one Undo step; a click without movement selects the element; Move/Copy commands operate on the whole selection; the bottom status bar has one left label with the selected count, not duplicated on the right, see §5.13.

---

## 8. Mandatory tests

- `camera_revit_2d_middle_drag_pan_and_no_left_pan`
- `camera_revit_wheel_always_zoom_at_pointer_2d_3d`
- `camera_revit_ctrl_middle_drag_zoom`
- `camera_revit_3d_middle_pan_shift_middle_orbit`
- `camera_revit_orbit_pivot_selection_and_keep_upright`
- `camera_revit_orbit_explicit_pivot_center`
- `camera_revit_double_middle_zoom_fit`
- `camera_revit_typed_zr_ze_zo_zp_zc_za_zs`
- `camera_revit_zoom_history_prev_next_no_project_undo`
- `camera_revit_steering_wheel_f8_sectors_and_esc`
- `camera_revit_viewcube_click_drag_home_orient_menu`
- `camera_revit_no_middle_button_shift_right_fallback`
- `camera_revit_legacy_profile_regression`
- `revit_draw_shift_forces_horizontal_vertical`
- `revit_draw_auto_ortho_and_alignment_guides`
- `revit_draw_tab_cycles_snaps_and_so_overrides`
- `revit_selection_prehighlight_and_tab_cycle_overlaps`
- `revit_selection_tab_chain_and_partial_chain`
- `revit_middle_pan_and_draw_click_pointer_handlers`
- `revit_line_one_click_chain_and_ctrl_add_selection`
- `revit_selection_window_vs_crossing_elements`
- `revit_selection_ctrl_add_shift_remove_esc`
- `revit_selection_ctrl_shift_box_add_remove_and_empty_click`
- `revit_selection_move_drag_all_selected_one_undo`
- `revit_selection_move_command_whole_selection`

---

## 9. Estimate

3–4 weeks: rebinding existing handlers (`pointer-ui.js`, `site-view3d.js`, `keys-ui.js`, `camera.js`) — 3–5 days; two-letter command buffer, camera history, and pivot point — 3–4 days; ViewCube menu, navigation bar, and SteeringWheels — 4–6 days; `Shift` orthogonality, snap alignment, and snap cycling — 3–4 days; element selection, `Tab` cycling of overlaps/chains, and boxes — 4–5 days; help, localization, and regression tests — 2–3 days.
