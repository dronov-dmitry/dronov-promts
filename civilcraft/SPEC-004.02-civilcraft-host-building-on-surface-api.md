# SPEC-004.2. CivilCraft Host: API for Siting a Building on a Topographic Surface

- **ID:** SPEC-004.2
- **Date:** 2026-12-27
- **Status:** design (not implemented)
- **Scope:** CivilCraft host changes only (`app/`, `devshell/site/assets/js/`)
- **Base:** implemented host of `ТЗ-004.01` (`api.model.read`, `setTopography`, `reloadAddon`, `build-desktop.mjs` patch)
- **Related:** `ТЗ-005.2` (plugin and building-siting script), `ТЗ-006` (analogous contour for a bridge), `ТЗ-001/003` (`.civilcraft` format)

---

## 1. Goal

Give an ABI 1 plugin a safe, once-implemented-in-the-host way to **measure the terrain under a building footprint and "site" the building on the surface**: create a platform/pad with a floor elevation and slopes, optionally place an IFC building model, all in **one Undo step** with surface recomputation and an event for the UI. The plugin must not know the internals of `Project` or duplicate TIN logic.

## 2. Boundaries

**In scope:** reading surface elevations, graphical selection of the footprint, creating/updating a pad and attaching an IFC model in `project.state`, Undo, recomputation, limits, and audit.
**Out of scope:** parametric geometry of the building itself and structural calculations (that is `ТЗ-005.2`), the building BIM editor (BIMCraft), bridges (`ТЗ-006`), changes to the base ABI 1 (`ТЗ-004.01`).

## 3. Required host APIs (`api.model`, via `window.ccAddonModel` and forwarding in `app/addons.js`)

### 3.1. `api.model.current()` — extension
Returns `{ name, file, units, crs }` (add `units`, `crs` from `Project.state`), so that the script knows the coordinate system and units.

### 3.2. `api.model.surfaceElevation(x, y, opts = {}) → number | null`
- `x, y` — coordinates in project metres; `opts.which`: `'existing'` (default, `project.eg().surface`) or `'graded'` (`graded().surface`).
- Calls `surface.elevationAt(x, y, 1e-6)`; returns a finite number or `null` outside the surface / when there is no TIN.
- Limits: up to 512 calls per `run_script`; read-only; no filesystem access.
- Implementation: thin wrapper in `civilcraft/app/civilcraft.js` → `sharedApi.model` in `app/addons.js`, following the pattern of `model.read` / `model.setTopography`.

### 3.3. `api.model.pickFootprint(opts = {}) → Promise<{ points:[{x,y}], closed:true } | null>`
Graphical input of the building footprint without typing coordinates:
- reuses CivilCraft's existing `armPick` / `pick-ui.js` / `shape-pick-ui.js` infrastructure and plan snapping;
- supports modes: rectangle from two corners (`mode: 'rect'`) and arbitrary polygon by clicks (`mode: 'polygon'`), Enter/double-click finishes, Backspace removes the last point, **Esc cancels and returns `null`**;
- optionally `opts.existing: true` — select an already drawn closed feature line / parcel on the plan;
- on completion returns points in project metres; the plugin's form may be temporarily hidden and restored (analogous to the license `onClose`).

### 3.4. `api.model.setBuildingSite(spec, opts = {}) → { ok, count, padId, placed }`
`spec`:
```
{
  name,                       // name of the site/building
  footprint: [{x,y}, ...],    // closed contour in project metres
  zFloor,                     // floor/platform elevation
  rotation,                   // degrees (for IFC orientation)
  pad: { slope, cut, fill, method } | null,   // platform parameters
  ifc: { name, text } | null, // IFC 4.3 text or file placed at ( centroid.x, centroid.y, zFloor )
  align: 'mean'|'min'|'max'|'manual'
}
```
Behavior:
- creates/updates a **pad/platform** in `project.state.pads` (or a separate footprint object, if that is the convention adopted in ТЗ-001/003) along the `footprint` contour with elevation `zFloor` and slopes;
- if `ifc` is supplied, places the IFC model in the project coordinate system centered at the footprint centroid, `z = zFloor`, with rotation `rotation` (reconciling `IfcSite`/`IfcBuilding`/`IfcLocalPlacement`, units m, CRS from the project);
- everything executes through **one** `project.change('Building on surface', ...)` — one Undo/Redo step;
- calls `project.rebuildDerived()`, `window.ccAddonModel.changed('building-site')` / `cc-addon-model-changed`, so the 3D view, contours, and earthwork volumes update;
- returns `{ ok: true, count, padId, placed }` or `{ ok: false, error }` without partial model changes (validation before `change()`).

### 3.5. `api.model.buildingSitePreview(spec) → { elevations, minZ, maxZ, meanZ, cutM3, fillM3, conflicts }`
Calculation/preview only for the **Check** button: does not change `project.state`, returns elevations at corners/center, volume estimates, and conflicts with existing objects.

## 4. Limits and protection

- Contour: 3..256 points, finite coordinates within reasonable project bounds, non-self-intersecting, area ≤ 100,000 m² (protection against destroying the TIN).
- `zFloor`: finite number within terrain range ±10,000 m; `pad.slope > 0`, `cut/fill` bounded.
- IFC: only valid IFC 4.3 text/buffer up to 20 MB, no external references or scripts; parsing in an isolated scope, refusal on error without writing to the project.
- No arbitrary filesystem access: the IFC file is passed by the plugin as data (or via the already permitted `cadcraftDesktop.openDialog` on an explicit click).
- `read` permission + explicit user action (**Run** button); **Check** is available in anonymous Free, **Run** is subject to the general licensing policy of `ТЗ-005.01`.
- Audit in Activity: name, point count, `zFloor`, volumes — without IFC contents and without confidential data.

## 5. Compatibility

- Does not break the 27 existing add-ons or ТЗ-003; adds only optional methods on `api.model` and `window.ccAddonModel`.
- The `.civilcraft` format does not change beyond what was adopted in ТЗ-001/003: the site is stored in the existing `pads`/`state` structure, IFC — in CivilCraft's IFC export/import layer (pair `<name>.civilcraft.json` + `<name>.ifc`).
- IFC 4.3 round-trip: CivilCraft → BIMCraft → CivilCraft without loss of building geometry, elevations, or footprint.

## 6. Host acceptance criteria

1. `surfaceElevation(x,y)` returns the real TIN elevation at the point and `null` outside the surface; `graded`/`existing` are distinguished.
2. `pickFootprint` provides graphical input of a rectangle/polygon/existing line; Esc cancels without changes.
3. `buildingSitePreview` does not change the project and returns elevations/volumes/conflicts.
4. `setBuildingSite` creates a pad + places IFC in one coordinate system, in **one Undo**, with `rebuildDerived()` and the `cc-addon-model-changed` event; `Ctrl+Z` fully rolls back.
5. An invalid contour, elevation, or broken IFC is rejected before writing, and the project remains unchanged.
6. Regression: 27 add-ons, ТЗ-003, ТЗ-004.01, `setTopography`, and the desktop build work.

## 7. Mandatory tests

- `host_surface_elevation_existing_and_graded`
- `host_pick_footprint_rect_polygon_esc`
- `host_building_site_preview_no_mutation`
- `host_building_site_single_undo_and_rebuild`
- `host_building_site_ifc_roundtrip_units_crs`
- `host_building_site_invalid_input_atomic_refusal`

## 8. Estimate

1–2 weeks (following the already implemented `setTopography` plus reuse of `armPick` and CivilCraft's IFC import).
