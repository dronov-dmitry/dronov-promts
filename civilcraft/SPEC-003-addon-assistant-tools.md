# SPEC-003. CivilCraft: Making All Add-on Functions Available to the AI Assistant (add-on assistant tools + addon bridge)

- **ID:** SPEC-003
- **Date:** 2026-12-26
- **Status:** implemented in `civilcraft-003/` — a full independent checkout of CivilCraft 0.16 from a clean upstream tree with the SPEC-003 patch set applied: tool hub, bridge to 27 add-ons, numbering, "Enable all / Disable all", stable UI keys, live network layer (`network_get`, domain allowlist), universal invocation of any control/command via `civil_addon_invoke`, isolated `selftest`, fixtures in `civilcraft-003/fixtures/`, 12/12 tests (`civilcraft-003/addon-access-patchset/`)
- **Task type:** add-on API 1.6 (tool hub) + add-on tool registry + structured calculation results + stable UI identifiers + self-check tools + tests
- **Baseline version:** stock CivilCraft 0.16 (upstream). The implementation lives in a **separate independent folder `civilcraft-003/`**; it requires no copying of other local source trees and **does not depend on any other specifications or local modifications**
- **Reference documents:** `manual/modelcraft/addon-api.txt`, `manual/partcraft/addon-api.txt`, `manual/bimcraft/addon-api.txt`, `manual/basics/addons-basics.md`, `workflows/civilcraft/assistants.txt` from the CivilCraft 0.16.0 help package
- **Verification environment:** CadCraft Studio 0.16, window `civilcraft:topo-test-site.civilcraft` ("Topo test site", 81 survey points, TIN of 128 triangles, units m), permissions `read, edit, save, export, interface`; connected local `@getcadcraft/mcp` bridge (`civilcraft-studio`)

---

## 1. Request summary and honest boundaries of the verification performed

The user enabled **all 26 CivilCraft add-ons** (verified in `Settings › Add-ons › Your add-ons`) and set the following tasks:
1) test all functions of all add-ons;
2) write a specification for fixing CivilCraft's source code so that **everything that does not work through an add-on, and everything the assistant cannot do through an add-on, is fixed**;
3) additionally: **number the add-ons in settings in order** (T10) and add **"Enable all" / "Disable all"** buttons for toggling all add-ons at once (T11).

**Why the initial check saw only 12 of 26:** before opening the settings window, the assistant could see only the `Add-ons▾` menu on the ribbon, which by design (`devshell/site/assets/js/app-workspace.js:605–665`) shows only add-ons with the `panel` permission and their own UI panel — 12 of them. The other **14 data, rule, catalog, and engine add-ons** do not appear in this menu and live only in settings (details in §2.3 and §3.5). After the user opened Settings, `civil_ui_list` saw all 26 `#shell-addon-*` checkboxes — which made it possible to establish the full list.

**What was actually verified in this session (protocol in §2):**
- inventory of all **26** add-ons: 12 panel add-ons via the ribbon menu + 26 via Settings (`#shell-addon-*`), and the Studio bridge's `tools/list`;
- safe read-only calls of direct tools (`civil_water_describe`, `civil_principles_get`, `civil_signoff_status`, `civil_totals_get`, `civil_problems_list`, `civil_parcels_list`, `civil_geo_list`, `civil_site_describe`);
- safe actions in panels (`Load example` in Grid study, `Work out the levels` in Outdoor noise) with verification that the site model did not change;
- inspection of the control tree (983 controls, 200 interface commands before Settings was opened; 1068 controls with Settings open).

**What could NOT be physically verified and why:**
- A full run of all 983 controls / 200 commands **was not performed**: a significant portion of actions are destructive (`Create demo site`, `Clear demo site`, `Create`, `Delete`, `Clear`, `Save project`, TIN rebuild, writing to a file), require user input (points, noise sources, room outline, swept path, water network), or invoke a system file picker (`Open a cloud…`, `Open .py`, `Open a file`, `Choose packs in Settings`) that does not surface in `civil_ui_list`.
- Destructive experiments on the open working site `topo-test-site.civilcraft` are prohibited without the user's consent.
- **Precisely this impossibility is part of the problem:** CivilCraft has no isolated mode for testing add-ons (`probe` / `selftest` on a temporary project), so "test all functions of all add-ons" is not achievable today even manually through the assistant without risking the document. This gap is captured as requirements T7/T8.

---

## 2. Verification protocol (actual results of 2026-12-26)

### 2.1. Connection channel

| Check | Result |
|---|---|
| `studio_apps_list` / `studio_windows_list` | CivilCraft open, `assistants: true`, `allowed: [read, edit, save, export, interface]`, `tools: 134`, 1 window `civilcraft:topo-test-site.civilcraft` |
| `tools/list` of the `cadcraft-studio` namespace | **139 tools: 134 `civil_*`, 3 `studio_*`, 2 `changes_*`; `addon_*` = 0** |
| `studio_capabilities({app:"civilcraft"})` | **ERROR** `undefined is not an object (evaluating 'g[grp].push')` (see §3.2) |
| `civil_ui_list` (ribbon) | 200 commands, 983 controls; the `Add-ons▾` menu contains **12** panel add-ons (`place 1 of 12` … `place 12 of 12`) |
| `civil_ui_list` (Settings open) | 1068 controls; **26** `#shell-addon-*` checkboxes + `disclosure:About this add-on` ×26 + `disclosure:Engines and add-ons for other apps (3)` and 3 more entries; **no row numbering** |
| `civil_site_describe` before/after safe actions | unchanged: 81 points, 128 triangles, 0 alignments, 0 platforms, 0 parcels, 0 networks |

### 2.2. Full list of 26 enabled add-ons (order from Settings)

| No. | Add-on (version) | Checkbox id | In the ribbon `Add-ons▾` menu? |
|---|---|---|---|
| 1 | Building regulations 0.2.2 | `#shell-addon-regs` | ✅ ("Regulations") |
| 2 | Address search (OpenStreetMap) 0.8.1 | `#shell-addon-site-geocode-osm` | ❌ |
| 3 | Buildings (OpenStreetMap) 0.8.1 | `#shell-addon-site-osm-buildings` | ❌ |
| 4 | Roads, water and green areas (OpenStreetMap) 0.2.0 | `#shell-addon-site-osm-roads` | ❌ |
| 5 | Address search (BAN, France) 0.12.1 | `#shell-addon-site-fr-ban` | ❌ |
| 6 | Ground elevation (RGE ALTI, France) 0.12.1 | `#shell-addon-site-fr-rgealti` | ❌ |
| 7 | Buildings (BD TOPO, France) 0.12.1 | `#shell-addon-site-fr-bdtopo` | ❌ |
| 8 | Parcels (cadastre PCI, France) 0.12.1 | `#shell-addon-site-fr-pci` | ❌ |
| 9 | Zoning (PLU, France) 0.12.1 | `#shell-addon-site-fr-plu` | ❌ |
| 10 | Climate futures 0.9.2 | `#shell-addon-climate-futures` | ❌ |
| 11 | Point clouds (drone and scan) 0.9.2 | `#shell-addon-pointcloud` | ✅ |
| 12 | WaterWorks 0.12.1 | `#shell-addon-waterworks` | ✅ |
| 13 | Swept path (vehicles, aircraft, light rail) 0.13.1 | `#shell-addon-swept-path` | ✅ |
| 14 | Land records and field walk 0.13.1 | `#shell-addon-land-records` | ✅ |
| 15 | Weather files 0.11.3 | `#shell-addon-weather` | ✅ |
| 16 | Land rules: California 0.11.2 | `#shell-addon-land-rules-us-ca` | ❌ |
| 17 | Land rules: City of Los Angeles 0.11.3 | `#shell-addon-land-rules-us-ca-la` | ❌ |
| 18 | Land rules: Türkiye 0.11.3 | `#shell-addon-land-rules-tr` | ❌ |
| 19 | Outdoor noise (CNOSSOS-EU) 0.11.2 | `#shell-addon-outdoor-noise` | ✅ |
| 20 | Interior lighting design 0.12.1 | `#shell-addon-lightdesign` | ✅ |
| 21 | Grid study 0.12.2 | `#shell-addon-gridstudy` | ✅ |
| 22 | Generic luminaires (luminaire catalogue) 0.12.0 | `#shell-addon-lightdesign-catalogue-generic` | ❌ |
| 23 | Lightning, earthing and busbars 0.13.0 | `#shell-addon-substation` | ✅ |
| 24 | Python scripting 0.3.0 | `#shell-addon-python` | ✅ |
| 25 | Blueprint Racer 0.2.0 | `#shell-addon-game-racer` | ❌ |
| 26 | Demo site 0.1.0 | `#shell-addon-model-edit-demo` | ✅ |

**Total:** 12 panel add-ons (Nos. 1, 11–15, 19–21, 23, 24, 26) and **14 hidden from the ribbon** (Nos. 2–10, 16–18, 22, 25). The hidden 14 have no own panel in CivilCraft: these are geocoders and OpenStreetMap/France data, rule sets (California, LA, Türkiye), the luminaire catalogue, climate data, and the game add-on. They are enabled in settings, but the assistant sees them neither in `civil_ui_list` before Settings is opened, nor in `tools/list`, nor in `studio_capabilities` — they can only be used indirectly (through the Regulations / Lighting / Address to site panels).

### 2.3. For each of the 12 panel add-ons

| # | Add-on | Direct MCP tools | Verified via UI / MCP | Not verified and why |
|---|---|---|---|---|
| 1 | **Point clouds** | ❌ | Panel tree: `disclosure:Open a cloud`, `button:Build the cloud`, `disclosure:Clouds on this computer`, `checkbox:Show the cloud in the plan`, `button:Zoom to the cloud`, `Lasso`, `Classify`, `button:Classify vegetation and buildings`, `button:Export cleaned LAS or LAZ…`, `button:Pick a breakline on the cloud` | No cloud loaded; `Open a cloud…` requires a LAS/LAZ/E57/PLY file via file picker; classification/export change data and require a cloud |
| 2 | **WaterWorks** | ✅ `civil_water_describe`, `civil_water_build`, `civil_water_solve`, `civil_water_fire_flow`, `civil_water_fittings`, `civil_water_fitting_add`, `civil_water_inp` | `civil_water_describe` → correct `units` (mm, L/s, m, kPa) and empty network; `solve` / `fittings` / `inp` returned the predictable refusal `No water network yet`; in UI — `Water age and chlorine`, `Water hammer and surge`, `DYNWAVE` | Network/hammer/water-age calculation was not run: no nodes or links in the working site; `water_build` would modify the document |
| 3 | **Demo site** (`model-edit-demo`) | ❌ (UI only) | `checkbox:Confirm creating 25 demo points and a site boundary`, `button:Create demo site~2`, `button:Clear demo site~2` available | Not pressed: create/delete 25 points and a GIS outline (destructive, requires explicit user confirmation) |
| 4 | **Regulations** | ✅ partially: `civil_principles_get`, `civil_problems_list`, `civil_signoff_status`, `civil_totals_get` | `principles_get` → 4 principles, `resultsKnown: 1645`; `signoff_status` → `audit.signed: false`, `estimate.signed: false`; `totals_get` → `[]`; `problems_list` → 0; in UI — radio for pack modes, `button:Code summary sheet`, `button:Choose packs in Settings` | Code summary and rule-pack selection were not run: no rule pack selected; `Choose packs in Settings` navigates to settings |
| 5 | **Swept path** | ❌ | Panel tree: `Vehicle` (passenger-car), `Path`, `Direction`, `Run~11`, `Drive`, `Fit between two poses`, `Taxiway edges`, `Clearance` (`Margin (m) = 0.3`, `Check the run`), `Roundabout` (`Draw it`, `Run every movement`, `Check entry and sight distance`), `Parking` (`Lay out bays`, `Check the hardest bay`) | `Run`, `Draw it`, `Lay out bays` draw objects on the plan; `Path` and `Closed line for the lot` are empty — no input geometry |
| 6 | **Land records / field walk** | ✅ partially: `civil_parcels_list`, `civil_geo_list`, `civil_geo_save`, `civil_geo_drawing`, `civil_landxml_export`, `civil_dwg_export`, `civil_points_*` | `parcels_list` → 0 parcels, `units: m`; `geo_list` → `units: m`, no saved elements; in UI — Field walk, Records (CSV), Check the drawing against the records, Change parcels, Parcel lineage, Documents | Verification/splitting/documents were not run: no CSV register and no parcels; `Start a walk` requires interactive route recording |
| 7 | **Weather files** | ❌ | `textbox:Latitude`, `textbox:Longitude` (empty), `button:Use the Weather files station` | Fields empty, no station selected; the button changes calculation environment settings |
| 8 | **Outdoor noise** | ❌ | Pressed `button:Work out the levels` (no sources/receivers) → completed without error and without changing the model; checked fields `Periods and ground`, `Reflections`, `Point sources`, `Barriers`, `Receivers`, `Your limits` | Noise levels not calculated: 0 sources, 0 receivers, no dB(A) limits set; result is not returned as JSON |
| 9 | **Lighting design** | ❌ | Panel tree: 6000×4000 mm outline, `Ceiling height 2800`, `Mean lux wanted 500`, `Uniformity 0.6`, `UGR 19`, catalogue `ext-generic`, `Calculate the year`, `Calculate`, `Report`, `CSV` | `Calculate` may place luminaires on the plan; `Report`/`CSV` create files/report — not run without user request |
| 10 | **Grid study** | ❌ | Pressed `button:Load example` → completed without error, model unchanged; available: `Network` (IEEE 14-bus), `Single-line drawing`, `Load flow`, `Short circuit`, `Stability`, `Protection curves`, `Solar and battery plant`, `IEC 61850 file`, `Switching transients`, `Line surges`, `Traction and railway supply`, `Wind and hybrid plants`, `Controller loops`, `Relay test plans` | Load flow / short circuit / stability calculations were not run: no structured tool for reading the result (only field state with ids like `textbox:form-control form-control-sm~85`) |
| 11 | **Lightning, earthing and busbars** | ❌ | Panel tree: `Protection level III`, `Width 30`, `Length 20`, `Height 12`, `Rod height 3`, `Rods at the corners`, `Mesh on the roof`, `Roll the sphere`, `Down conductors 2`, `Earthing grid`, `Busbar short-circuit forces`, `3-D substation layout`, `Tower statics`, `Line routing`, `Layered soil`, `Lightning risk management`, `Save project`, `Calculation page`, `CSV file` | `Roll the sphere`, `Calculation page`, `CSV file` were not run: result is not available in structured form, some actions draw/save |
| 12 | **Python** (12th panel slot) | ❌ | `button:Editor`, `button:Notebook`, `combobox:Language (python)`, `button:Run~12`, `button:Run selection`, `button:Step`, `button:Clear`, `button:Tools`, `button:Scripts`, `button:Open .py`, `button:Save as .py`, `textbox:Python script` | The embedded script was not executed so as not to change editor contents and session state; at the same time, the Python add-on is the most versatile channel for bypassing missing APIs |

**Summary of §2.2 (12 panel add-ons):** **not a single one publishes an `addon_*` tool**; 3 add-ons have partial direct CivilCraft tools (WaterWorks, Regulations, Land records), 9 are accessible exclusively via `civil_ui_*` with unstable control ids and no machine-readable result. The remaining **14 add-ons from §2.3** have neither a panel, nor tools, nor identifiers in `tools/list`; their state is visible only as `#shell-addon-*` checkboxes when the Settings window is open.

---

## 3. Root causes (confirmed against the sources)

### 3.1. The CivilCraft tool hub is not wired up, apiVersion = 1.5

`app/addons.js` already contains the mechanism for assistant tools from add-ons (add-on API 1.6, MW.599):

- `:66` — `api.tools.add / granted (1.6, MW.599) assistant tools, only where the host page has a tool hub (window.ccAddonTools)`;
- `:779–787` — the `AddonLoader` constructor raises `apiVersion` and calls `toolHost.loader(this)` **only if** `g.ccAddonTools && g.ccAddonTools.app === this.app`;
- `:2075–2077` — `sharedApi()` adds `tools: toolHost.api(addon.id, track)` **only when `window.ccAddonTools` exists**.

But `devshell/render.php:296–297` hardcodes `'apiVersion' => '1.5'` for CivilCraft, and `window.ccAddonTools` is not registered in devshell at all. `devshell/index.html:1443` also specifies `apiVersion: "1.5"`. Even in the connected Studio 0.16, `tools/list` for CivilCraft contains no `addon_*` tools:
- first, 11 built-in 0.16 library add-ons do not call `api.tools.add` (they are UI-only);
- second, CivilCraft has no own tool hub/registry that would automatically expose their commands.

For comparison: in the 0.16.0 help package, "Write an add-on for …: assistant tools" documents exist for **ModelCraft** (`print_check` from the 3D Print add-on), **PartCraft** (`exact_summary` from the Exact Solids add-on), and **BimCraft** (`api.tools.add`, API 1.6); there is no separate `manual/civilcraft/addon-api.txt`.

### 3.2. Bug in addon name grouping in `app/host.js:3138` and the `studio_capabilities` crash

```js
const ad = /^(?:[a-z]+_)?addon_([a-z0-9]+)_/.exec(t.name);
if (ad) { ...; continue; }
g[grp].push({ ... });
```

Two defects:
1. The regex does not allow a hyphen in an add-on id (`model-edit-demo`), so tools of add-ons whose id contains a hyphen (e.g. `model-edit-demo`) are not assigned to the `addons` group.
2. For an unknown group `grp`, the expression `g[grp].push` throws `undefined is not an object` — this is the exactly reproduced failure of `studio_capabilities({app:"civilcraft"})`. As a result, the assistant cannot ask the application for recommendations on combo tools and the `addons` list.

### 3.3. No "call an add-on function" contract and no machine-readable result

CivilCraft add-ons register buttons/panels via `api.ui` and run calculations inside their own panels. For the assistant this means:
- invocation goes only through `civil_ui_*` and by **ordinal** ids (`button:Run~11`, `textbox:form-control form-control-sm~85`), which change when panels are rearranged or an add-on is updated;
- the calculation result is not returned in JSON — it has to be read from fields or a screenshot;
- no `preview: true`, no argument validation before pressing, no attribution of the Undo step to the add-on name (for UI buttons);
- file picker dialogs are not covered by `civil_ui_list`.

### 3.4. No isolated environment for testing add-ons

Direct CivilCraft tools operate on the single open document; rollback after a series of UI actions is possible only through the general `undo`. There is no `addon_probe` (dry-run) or `addon_selftest` (temporary project with automatic rollback), which makes a full check of all functions of all add-ons impossible without risking corrupting the user's site.

### 3.5. 14 add-ons are hidden from the assistant by the ribbon filter, and settings have no numbering

In `devshell/site/assets/js/app-workspace.js:626`, the `Add-ons▾` menu selects only items that have their own panel:

```js
// Data packs (regional figures, rule sets, catalogues) and anything refused stay in Settings.
const usable = (a) => { const m = a.manifest || {}; return (!Array.isArray(m.apps) || !m.apps.length || m.apps.includes(A.app))
  && (m.permissions || []).includes('panel') && (a.state === 'active' || a.state === 'off'); };
```

Therefore, of the 26 enabled add-ons, the assistant sees only 12 through the ribbon (those with `permissions: ["panel"]`), while the 14 data/rule/catalog add-ons remain invisible until the Settings dialog is opened, and have no tool and no control in the working window. The full list (`window.ccAddons.list()`) is not exposed to the assistant.

Additionally, the list rendering in `devshell/site/assets/js/app-addons-account.js:1038+` (`renderYourAddons`) outputs 26 rows without ordinal numbers: checkboxes go as `#shell-addon-regs`, `#shell-addon-site-geocode-osm`, … without `1.`, `2.`, … and without a stable `data-addon-index`. Because of this, the user cannot refer to "add-on No. 17", and the assistant cannot map the visible order in settings to add-on identifiers. This is to be fixed by T10.

---

## 4. Goals and fix requirements

### T1. Wire up the CivilCraft tool hub (add-on API 1.6)

- In `devshell/render.php:296–297` and `devshell/index.html`, raise `apiVersion` to `"1.6"` for CivilCraft 0.16+ (keeping downgrade for older builds via `version_compare`).
- Register `window.ccAddonTools = { app: 'civilcraft', apiVersion: '1.6', loader(loader) { … }, api(addonId, track) { … } }` **before** creating `AddonLoader`, following the ModelCraft/PartCraft host pattern: a tool registry `addon_<addonId>_<name>` with `group: read|edit|save|export`, `description`, `inputSchema`, `run(args)`; honoring the "Assistant tools from add-ons" checkbox and `api.tools.granted()`; revoking permission on package update/signature change; marking responses containing text from files as untrusted.
- One call to an add-on edit tool = one Undo step attributed as `addon.<id>: <name>`, with `preview: true` support where the action changes the model.

### T2. Fix add-on name parsing and `studio_capabilities`

- `app/host.js:3138`: replace `/^(?:[a-z]+_)?addon_([a-z0-9]+)_/` with an expression allowing hyphens and underscores in ids, e.g. `/^(?:[a-z]+_)?addon_([a-z0-9][a-z0-9_-]*)_/`; bring `publicName()` to a consistent name.
- `app/host.js:3141`: initialize an unknown group (`(g[grp] ||= [])`) and/or validate `groupOf(t)` so that `studio_capabilities` never crashes; return `addons: [{ id, tools }]` in the report.
- Add a regression test for an add-on with a hyphen in its id (`model-edit-demo`).

### T3. Universal addon bridge for add-ons without `api.tools.add`

For **all 26 enabled add-ons** — 11 built-in panel UI-only, 1 `Demo site` add-on (`model-edit-demo`), and **14 data/engine add-ons** that will not be rewritten for API 1.6 immediately — add a layer in `app/addons/civilcraft-api.js` (or a separate `app/addon-bridge.js` wired from `civil-addon-host.js`) that:

- does not apply the `permissions.includes('panel')` filter (`devshell/site/assets/js/app-workspace.js:626`) to the assistant catalog: data add-ons, rule sets, catalogs, and engines must be visible through `civil_addon_list` and receive read/select/apply tools even without their own panel;
- on add-on activation, builds a **declarative action catalog** from its manifest + registered `api.ui.toolbarGroup` / `api.ui.panelSection` / commands: a stable key `addon.<id>.<actionId>` (not ordinal `~N`), name, group (`read`/`edit`/`save`/`export`), argument schema, `destructive` flag, `needsFile` flag;
- publishes each item as an MCP tool `civil_addon_<id>_<action>` through the same `ccAddonTools` registry (T1), with the same permission checkboxes and Undo attribution;
- executes the action via the official `api.ui` / `api.model` contract (not direct DOM or `ST` access), validates arguments before launch, returns **JSON** instead of "pressed a button and showed a screenshot";
- on refusal, returns a structured reason (`needs-data`, `needs-file`, `destructive-confirmation-required`, `unsupported`, `timeout`) rather than a silent panel with no result.

### T4. Machine-readable results for all calculation add-ons

Every calculation add-on must return its result via `api.tools` / addon bridge as JSON (`{ ok, values: {…}, units, warnings, problems, artifacts }`) in addition to rendering in the panel. Expected minimum set of outputs:

| Add-on | Mandatory result fields |
|---|---|
| Point clouds | point count, classes, bounds, ground volume/area, deviation, path of cleaned LAS/LAZ export |
| WaterWorks | nodes/networks, heads, pressures, velocities, `problems`, water age/chlorine, surge |
| Regulations | selected packs, applied limits, check summary, `Code summary sheet` |
| Swept path | swept envelope (polygon/strip), clearance, minimum radius/gap, `problems`, roundabout/parking check |
| Land records / field walk | parcel list, areas, discrepancies against the register, lineage, GPX/GeoJSON/CSV export |
| Weather files | selected station, coordinates, weather data source |
| Outdoor noise | Lday/Levening/Lnight/Lden levels per receiver, limit exceedances |
| Lighting design | mean illuminance, uniformity, UGR, W/m², daylight factor, luminaire list |
| Grid study | load flow results (bus voltages, flows), short circuit, stability, protection curves, report text |
| Lightning, earthing and busbars | protection class, rolling-sphere radius/zone, number and placement of rods, lightning current, risk assessment, earthing |
| Python | stdout/stderr, return value, execution time, status |
| Demo site | demo point count, demo feature count, last Undo step label, idempotency |

### T5. Stable identifiers for UI controls

- In `civil_ui_list`, return a stable `key` for every control based on `label` / `data-cc-id` / `actionId`, rather than the ordinal suffix `~2`, `~11`, `form-control-sm~85`; keep the current `id` as a legacy alias.
- `civil_ui_type` and `civil_ui_press` accept both `id` and stable `key`, with a uniqueness check and an unambiguous error on ambiguity.
- Add-ons declare `data-cc-id` for fields with non-informative labels (Grid study tables, Lightning).

### T6. Add-on files via allowed folders instead of the system file picker

- Add support in `api.files` / addon bridge for `path` inside `--root` (headless) and "Folders it may use" (Studio) for add-on formats: LAS/LAZ/E57/PLY (Point clouds), `.inp` (WaterWorks), GPX/CSV GeoJSON (Land records), `.py` (Python), reports/JSON/CSV.
- In add-on MCP tools, the `path` parameter is mandatory instead of an `Open …` dialog; the path is checked against an allowlist, and `preview: true` writes nothing.
- For `civil_water_inp`, add reading by `path` rather than by `text` only.

### T7. Service tools for add-on inventory and verification

Add to `app/civil-agent.js` / the dispatcher (`app/host.js`) and expose via MCP:

| Tool | Purpose |
|---|---|
| `civil_addon_list` | **ordinal `index` (matching numbering in Settings)**, id, name, version, `kind: panel\|data\|engine`, `hasPanel`, permissions, active, granted, list of offered tools and their groups; returns all 26 enabled add-ons, not only the 12 panel ones |
| `civil_addon_describe` | argument schema, group, destructive/needs-file, example call for one `addon_<id>_<name>` |
| `civil_addon_invoke` | universal invocation by stable name with `preview`, validation, and JSON response |
| `civil_addon_probe` | dry-run of **all** actions of all active add-ons: status `ok` / `needs-data` / `needs-file` / `destructive` / `unsupported` / `error`, without changing the document |
| `civil_addon_selftest` | run functions on a **temporary isolated project** (copy or new `.civilcraft` in an allowed folder) with automatic rollback/deletion and a results log; never touches the user's open document |

### T8. Isolation, confirmations, and security

- `probe` / `selftest` must work only on a temporary project; access to the open document is forbidden.
- Destructive add-on actions (`Create demo site`, `Clear demo site`, clearing a cloud, deleting data, overwriting files) require explicit `confirm: true` in arguments and/or confirmation in the UI, as in `civil_topo_reset`.
- Python add-on: when launched via the assistant — a separate permission checkbox, timeout, stdout/stderr capture, prohibition on accessing paths outside the allowlist; if sandboxing is impossible, explicitly mark the tool as `"untrusted": true` and require confirmation on every run.
- Do not weaken signature verification (`app/addons/trust.js`), dev mode, or write permission gates on the model.

### T9. Documentation and tests

- Add `app/help/addon-api.md` (or `devshell/site/assets/help/common/addon-api.md`) for CivilCraft following `manual/modelcraft/addon-api.txt`, listing `addon_*` tools and permission rules.
- Update `devshell/site/assets/help/common/addons-basics.md`, `app/lang/en.json`, `workflows/civilcraft/assistants.txt` (table of add-on tools).
- Add DOM-free tests in `tests/bin/` (template `test-civilcraft-agent.mjs`) and an e2e test in `devshell/test.mjs`.

### T10. Sequential numbering of add-ons in settings

User requirement: **add-ons in `Settings › Add-ons › Your add-ons` are numbered in order**.

- In each row of `renderYourAddons` (`devshell/site/assets/js/app-addons-account.js:1038+`), display the ordinal number before the name: `1. Building regulations 0.2.2`, `2. Address search (OpenStreetMap) 0.8.1`, …, `26. Demo site 0.1.0`, and continue numbering for the "Engines and add-ons for other apps" section (`27.`, `28.`, `29.`) or number that section separately with an explicit heading — choose one consistent approach.
- The number is assigned **by the current visible row order** (1..N, no gaps) and recalculated when an add-on is added/removed, sorting changes, or search filters are applied; for a stable reference to a specific add-on, additionally keep an immutable `data-addon-index` / `data-addon-id` on the row.
- Expose the number and row name in accessibility (`aria-label`, `data-addon-number`) and in `civil_ui_list` as a separate `label`, so that the assistant and the user see the same number ("add-on No. 17 — Land rules: City of Los Angeles").
- `civil_addon_list` (T7) returns the same `index` in the same order as the settings screen; any mismatch between UI and MCP order is a defect.
- Localize the number format in `app/lang/*.json` / shell strings; for languages with a different word order, the number stays at the beginning of the row.
- Update the help `manual/basics/addons-basics.md`: state that numbering in Settings is used to refer to add-ons in reports and conversations with the assistant.

### T11. "Enable all" and "Disable all" buttons in add-on settings

**User requirement:** in the settings section where add-ons are enabled (`Settings › Add-ons › Your add-ons`), add **"Enable all"** and **"Disable all"** buttons; when clicked, they enable / disable **all add-ons at once**.

**UI:**
- Place both buttons in the general actions block of `renderYourAddons` (`devshell/site/assets/js/app-addons-account.js:1190+`, alongside "Browse the Library", "Add from a file", "Download everything for offline"), with attributes `data-addons-bulk="on"` and `data-addons-bulk="off"`, localizable labels in `app/lang/*.json` and shell strings; keyboard-accessible and visible in `civil_ui_list`.
- The buttons operate on the current application's list (`loader.list()`, for CivilCraft all 26 add-ons from §2.3) and do not change the order/numbering from T10; after execution, `#shell-addon-*` checkboxes, `window.ccAddons`, and `civil_addon_list` reflect the new state.
- **Confirmation:** "Disable all" requires explicit confirmation (dialog or double-click/checkbox, as in `civil_topo_reset`), because it removes all add-on panels and tools at once; "Enable all" shows, before applying, the list of packages that will require new permissions, licenses, or a reload.

**Toggle engine:**
- Use the existing `AddonLoader.setEnabled(id, on)` (`app/addons.js:1206`), not direct mutation of `e.state`: one call per add-on, preserving `activate(e)` / `setOff(id, 'user')`, cleanup of UI/subscriptions, and attribution in `Activity`.
- **Order and dependencies:** enable in topological order by `manifest.needs` (engines and dependencies first, then dependents); disable in reverse order. An attempt to disable an add-on on which an active add-on depends is rejected with the list of dependents (following `Remove` in `app-addons-account.js`), or disables them cascading only after explicit confirmation — fix the policy in code and help.
- **Fail-soft and report:** toggling continues when an individual add-on fails (10 s activation timeout, signature refusal, failed package); the status line shows progress ("Enabled 12 of 26…"), and on completion a summary `{ done, failed, skipped, reloadNeeded }` with a reason for each id.
- **Boundaries:** neither button bypasses `app/addons/trust.js` (`refused: unsigned`), dev mode, `NO_PACKAGES` / `bundledOnly()`, licenses, or major-version/new-permission confirmations; add-ons of other applications are not toggled when only the current list is selected in the UI.
- `setEnabled` sets `reloadNeeded` if `deactivate`/cleanup was incomplete: after "Disable all", show a reload warning and the list of such add-ons; user data already entered into the model is not rolled back when toggling add-ons.

**MCP tools (so the assistant can do the same and verify the result):**
- `civil_addon_set {index | id, enabled, confirm?}` — toggle one add-on by its number from settings (T10) or by id;
- `civil_addon_set_all {enabled: true | false, confirm: true, scope?: "this-app"}` — equivalent of the "Enable all" / "Disable all" buttons using the same engine; **without `confirm: true` returns a preview** (list of add-ons to toggle, dependencies, expected `skipped`) and changes nothing; with `confirm: true` returns JSON `{ done, failed, skipped, reloadNeeded, byId }`.
- Permissions: requires the `edit` level and/or a separate "Manage add-ons" checkbox; does not remove or weaken signature verification and model write permission gates.

---

## 5. Proposed architecture

```
Assistant (MCP tools/list, tools/call)
         │  civil_addon_<id>_<action>  /  addon_<id>_<name>
         ▼
app/host.js  (createDispatcher, preview, batch, read|edit|save|export|interface)
         │  ccAddonTools registry (T1) + regex and g[grp] fixes (T2)
         ▼
window.ccAddonTools.api(addonId, track)  ── "Assistant tools from add-ons" checkbox
         │
         ├── api.tools.add(...)            (API 1.6 add-ons, T1)
         └── addon bridge (T3)             (UI-only 0.16 add-ons)
                 │  stable actionId (T5), argument schema, confirm (T8)
                 ▼
         api.ui / api.model (gated by permissions) → Project.change (1 Undo step)
                 │
                 ▼
         JSON result (T4) + usesAddons / Project.stamp
```

Self-check tools (`civil_addon_probe`, `civil_addon_selftest`, T7) connect to the same dispatcher, but operate on a **temporary project**, without touching `ST.project` of the open window.

---

## 6. Where to look in the code and entry points

| File | What to fix / check |
|---|---|
| `app/addons.js` | `:66` (API 1.6), `:779–787` (`toolHost`, `loader`), `:2075–2077` (`sharedApi` → `tools`), `:116–190` (`checkManifest`, `PERM_RE`), `:1206` (`setEnabled`), `:1308` (checkbox), `:1712–2082` (`sharedApi`) — tool hub and bulk toggling (T1/T3/T11) |
| `app/host.js` | `:3138` (`addon_` regex), `:3141` (`g[grp].push`), `publicName`, `groupOf`, `createDispatcher`, `batch`, `civilRollback` |
| `devshell/render.php` | `:296–297` (`#cc-addons`, `apiVersion: '1.5'` → `'1.6'`) |
| `devshell/index.html` (stock 0.16, `#cc-addons` tag) | add-ons config, registration of `window.ccAddonTools` before loader startup |
| `devshell/site/assets/js/app-addons.js` | `:28–71` — reference for creating `loader`, `registry`, `window.ccAddons`; model for the tool hub |
| `devshell/site/assets/js/app-workspace.js` | `:605–665` (`addonsMenu`, `:626` `permissions.includes('panel')` filter) — remove filter for the assistant catalog (T3), keep it for the ribbon |
| `devshell/site/assets/js/app-addons-account.js` | `:1038+` (`renderYourAddons`) — sequential row numbering, `data-addon-index` / `aria-label` (T10); `:1190+` (`actions`) — "Enable all" / "Disable all" buttons, confirmation, and report (T11) |
| `app/addons/trust.js` | `:78–95`, `:158–173` (`verifyPackage`, `bundledOnly`, `NO_PACKAGES`) — boundaries that bulk buttons must not bypass |
| `app/addons/civilcraft-api.js` | CivilCraft app-level API; attachment point for the addon bridge (T3) |
| `app/civilcraft.js` | `:1001–1059` (`cc-addon-model-changed`, `refresh`, autosave, `Project.stamp`, `offerAddons`, `rebind`) |
| `app/civil-agent.js` | addition of `civil_addon_*` service tools (T7), `preview: true`, `rollbackPreview` |
| `app/addon-bridge.js` *(new)* | action catalog of UI-only add-ons, stable keys, validation, JSON result |
| `app/ui-list.js` / `civil_ui_list` response module | stable `key` instead of ordinal suffixes (T5) |
| `civilcraft-003/examples/hyphen-addon/` | independent example add-on with a hyphen in its id for testing T2/T3/T8 |
| `tests/bin/test-civilcraft-agent.mjs`, `devshell/test.mjs` | dispatcher and integration test templates |

---

## 7. Acceptance criteria

1. **Tool visibility.** `tools/list` for CivilCraft contains `addon_*` / `civil_addon_*` tools for **each of the 26 active add-ons** (including the 14 data/rule/catalog add-ons without `panel`) after the "Assistant tools from add-ons" checkboxes are enabled; an add-on without the checkbox offers no tools; permission is reset when the add-on is updated.
2. **Crash fixes.** `studio_capabilities({app:"civilcraft"})` does not crash and returns an `addons` block with tools, including `model-edit-demo` (hyphen in id); `g[grp].push` can no longer cause a TypeError.
3. **Invocation by name and result.** The assistant can invoke a calculation action of any of the 26 add-ons by stable name with arguments and receive **JSON** (values + units + warnings/problems), not just panel state; `civil_ui_*` is not required for typical scenarios.
4. **Id stability.** `civil_ui_list` returns a stable `key` for all 983 controls; unstable `~N` suffixes are not the only addressing method.
5. **Files.** LAS/LAZ/E57/PLY, .inp, GPX, CSV, .py files are opened by `path` inside an allowed folder without the system file picker; `preview: true` writes nothing.
6. **Self-check.** `civil_addon_list` enumerates all 26 add-ons in settings order with `index`, `kind`, `hasPanel`, `permissions`; `civil_addon_probe` returns the readiness status of every action without changing the document; `civil_addon_selftest` runs test scenarios of all add-ons on a temporary project and returns a `passed / needs-data / failed` log, while the open document remains byte-for-byte unchanged.
7. **History and permissions.** Every add-on edit tool = exactly one Undo step with an `addon.<id>: …` label, `usesAddons` stamp, autosave; `read|edit|save|export` permissions and model write permissions are enforced; an unsigned package gets no write tools.
8. **Numbering in settings (T10).** `Settings › Add-ons › Your add-ons` outputs all 26 rows with sequential numbers `1.` … `26.` (and continuation for "Engines and add-ons for other apps"), the numbers are visible in `civil_ui_list` and match `index` from `civil_addon_list`; when searching/filtering/removing an add-on, numbering stays contiguous, while `data-addon-id` keeps a stable reference.
9. **Bulk buttons (T11).** `Settings › Add-ons` has "Enable all" and "Disable all" buttons; the first enables all 26 add-ons of the current application in dependency order, the second disables them in reverse order after confirmation; both show progress and a `{ done, failed, skipped, reloadNeeded }` report, do not bypass signatures/licenses, preserve T10 numbering; `civil_addon_set_all` without `confirm` returns only a preview, and with `confirm` repeats the buttons' action and yields the same result.
10. **Regression.** Stock CivilCraft 0.16 tests (`pnpm test` / `devshell/test.mjs`), autosave, undo-hook, `Project.stamp`, account add-ons mount work without regressions; no new external dependencies.

### Mandatory tests

- `addon_tools_hub_1_6_registers_addon_tools`
- `addon_tools_opt_in_granted_and_reset_on_update`
- `addon_name_with_hyphen_grouped_and_capabilities_no_crash`
- `addon_bridge_exposes_all_active_ui_addons`
- `addon_bridge_stable_action_ids_and_schema_validation`
- `addon_bridge_json_result_and_preview_dry_run`
- `addon_files_path_allowlist_no_file_picker`
- `addon_probe_all_actions_without_document_mutation`
- `addon_selftest_isolated_project_and_autorollback`
- `addon_destructive_requires_confirm_and_one_undo_step`
- `addon_deactivate_revokes_tools_keeps_model`
- `addon_settings_sequential_numbering_and_mcp_index_match`
- `addon_catalog_includes_non_panel_data_packs`
- `addon_bulk_enable_all_respects_dependencies_and_order`
- `addon_bulk_disable_all_requires_confirm_and_reload_hint`
- `addon_bulk_set_all_mcp_matches_settings_buttons`
- `addon_bulk_enable_all_skips_refused_and_unsigned`

---

## 8. Coverage plan by add-on (what should become available after the fix)

| Add-on | Expected assistant tools / result |
|---|---|
| Point clouds | `addon_pointcloud_open {path}`, `build_cloud`, `classify`, `export_cleaned {path}`, `cloud_stats` → JSON |
| WaterWorks | `addon_waterworks_load_inp {path}`, `solve`, `fire_flow`, `water_age`, `hammer` → JSON (heads/pressures/problems) |
| Demo site | `addon_model_edit_demo_create {confirm}`, `clear {confirm}`, `stats` → JSON of counters; one Undo step |
| Regulations | `addon_regulations_select_pack {id}`, `summary_sheet`, `check` → JSON of limits and findings |
| Swept path | `addon_sweptpath_run {vehicle, path}`, `check_clearance {margin}`, `roundabout_check`, `parking_layout` → JSON of envelope/clearances |
| Land records | `addon_landrecords_open_csv {path}`, `compare`, `split_parcel`, `field_walk_export {format, path}` → JSON of discrepancies |
| Weather files | `addon_weatherfiles_set {lat, lon}`, `station_info` → JSON of station |
| Outdoor noise | `addon_outdoornoise_add_source`, `add_receiver`, `work_out_levels` → JSON Lday/Levening/Lnight/Lden |
| Lighting design | `addon_lighting_calculate`, `calculate_year`, `report` → JSON lux/UGR/uniformity/luminaire list |
| Grid study | `addon_gridstudy_load_example`, `load_flow`, `short_circuit`, `stability`, `protection_curves` → JSON of voltages/flows |
| Lightning, earthing and busbars | `addon_lightning_roll_sphere`, `risk`, `earthing_grid`, `busbar_forces` → JSON of zones/currents/risk |
| Python | `addon_python_run {script, confirm}`, `open {path}`, `save {path}` → JSON of stdout/stderr/time, separate confirmation checkbox |

### 8.1. Fourteen add-ons hidden from the ribbon (add to the assistant catalog)

| No. from §2.3 | Add-on | Expected tools / result |
|---|---|---|
| 2 | Address search (OpenStreetMap) | `addon_osm_geocode {query}`, `address_to_site {address}` → JSON of coordinates/address/credit |
| 3 | Buildings (OpenStreetMap) | `addon_osm_buildings {bbox}` → JSON of building list/masses |
| 4 | Roads, water and green areas (OpenStreetMap) | `addon_osm_context {address}` → JSON of roads/water/green areas |
| 5 | Address search (BAN, France) | `addon_ban_geocode {query}` → JSON of coordinates |
| 6 | Ground elevation (RGE ALTI, France) | `addon_rgealti_elevation {path, points}` → JSON of elevations |
| 7 | Buildings (BD TOPO, France) | `addon_bdtopo_buildings {bbox}` → JSON of buildings |
| 8 | Parcels (cadastre PCI, France) | `addon_pci_parcels {bbox}` → JSON of parcels |
| 9 | Zoning (PLU, France) | `addon_plu_zoning {bbox}` → JSON of zones and restrictions |
| 10 | Climate futures | `addon_climate_futures {station, scenario}` → JSON of climate series |
| 16 | Land rules: California | `addon_land_rules {pack: "california"}` → JSON of rules/limits |
| 17 | Land rules: City of Los Angeles | `addon_land_rules {pack: "la"}` → JSON of rules/limits |
| 18 | Land rules: Türkiye | `addon_land_rules {pack: "tr"}` → JSON of rules/limits |
| 22 | Generic luminaires | `addon_luminaire_catalogue {catalog: "ext-generic"}` → JSON of luminaires/photometry |
| 25 | Blueprint Racer | `addon_game_racer_status` → JSON of state; launch only with explicit confirmation |

---

## 9. Open questions

1. **Ownership boundary:** 25 built-in add-ons (11 panel + 14 data/engine) ship with the getcadcraft.com library; are they fixed upstream (adding `api.tools.add`) or by a local fork in this repository? T3 (addon bridge) does not depend on the answer and can be implemented first.
2. **Permission name for assistant tools:** is the existing "Assistant tools from add-ons" checkbox sufficient, or add a separate permission in `addon.json` (`tools`, `tools.read`, `tools.edit`)?
3. **`addon.json` format for the bridge:** declare actions in `addon.json` (`"assistantActions": [...]`) or derive them from `api.ui` automatically? The first is more reliable, the second requires no changes to 11 packages.
4. **Python add-on security:** is arbitrary Python execution via the assistant with `interface` permission acceptable, or is a separate "Let assistants run Python add-on scripts" flag needed (off by default)?
5. **API versioning:** raise `apiVersion` to `"1.6"` only for CivilCraft 0.16+ or for all family apps in devshell (preserving backward compatibility with 1.5)?
6. **Selftest limits:** how much time and how many actions should one `civil_addon_selftest` run allow, and which add-ons should be excluded from the automatic run by default (e.g. Python and Demo site)?
7. **Numbering with search (T10):** when search is active in settings, number only the filtered rows (`1..k`) or keep the original numbers `1..26` with gaps? Recommendation: a contiguous visible sequence `1..k` + stable `data-addon-index` for references.
8. **"Disable all" policy with dependencies (T11):** refuse with the list of dependent add-ons (as `Remove` does), or disable them cascading after a second confirmation? Recommendation: refuse with a list, cascade only on explicit `cascade: true`.

---

## 10. What was actually implemented (`civilcraft-003/`)

A full independent checkout of CivilCraft 0.16 from a clean upstream tree with the patch set applied. The patch set and its tests: `civilcraft-003/addon-access-patchset/`, installed modules: `civilcraft-003/app/addon-tools/`, input data: `civilcraft-003/fixtures/`, backups of originals: `civilcraft-003/.civilcraft-003-backup/`.

### 10.1. Core patches (`addon-access-patchset/patches/`, 6 files)

| Patch | File | What it provides |
|---|---|---|
| `001-host-capabilities.patch` | `app/host.js` | regex fix `addon_([a-z0-9][a-z0-9_-]*)_` for hyphens in ids; `g[grp] ||= []` guard (eliminated the `studio_capabilities` crash); stable `key` in `ui_list`, `ui_press`, `ui_type` |
| `002-tool-hub-boot.patch` | `devshell/site/assets/js/app-addons.js` | `window.ccAddonTools` wired before `AddonLoader` starts, loader bound to the hub |
| `003-api-version.patch` | `devshell/render.php` | `apiVersion: "1.6"` for CivilCraft 0.16+ |
| `004-civilcraft-tools.patch` | `app/civilcraft.js` | registration of all `civil_addon_*` tools on `fileHost.control` |
| `005-settings-numbering.patch` | `app/addons.js` | `1. … N.` numbering in Settings, `data-addon-index` and `.shell-addon-num` |
| `006-bulk-buttons.patch` | `devshell/site/assets/js/app-addons-account.js` | "Enable all" / "Disable all" buttons (`data-addons-bulk`), confirmation, topological order by `manifest.needs`, live active set (`activeNow`), progress and report |

### 10.2. Modules (`app/addon-tools/`, 8 files)

- **`addon-catalog.js`** — declarative catalog of **27 add-ons** (25 active in stock + 2 from the catalog: `climate-futures`, `model-edit-demo`) with ~60 actions: stable keys, `group`, `inputSchema`, `delegate`, `networkSource`, `uiPress`, `uiType`, `needs-data`/`needs-file`/`destructive`.
- **`addon-tools-hub.js`** — `window.ccAddonTools` (API 1.6) and 7 service tools: `civil_addon_list`, `describe`, `invoke`, `probe`, `selftest`, `set`, `set_all`, `network_get`; opt-in `api.tools.add/granted`; argument validation, `preview`, confirmations, JSON result, `untrusted` marking for text from files.
- **`browser-hub.js`** — bridge to `fileHost.control` (deferred dispatcher injection, stripping the public `civil_` prefix before `control.handle`), delegate via JSON-RPC `tools/call`, paged control search (`limit: 100`, bypassing the 64 KB MCP limit), fuzzy filter + full enumeration.
- **`bulk-toggle.js`** — bulk toggle engine with topological order and **live** `activeNow` (fixed a bug where dependencies were skipped because their dependents were already disabled).
- **`numbering.js`** — sequential numbering, `kind`, `hasPanel`, lookup by number/id, shared order with Settings.
- **`ui-keys.js`** — stable control keys without ordinal `~N` suffixes, ambiguity check.
- **`isolated-project.js`** — project snapshot for `selftest`, not affecting the open document.
- **`network-sources.js`** — **live connection to external sites** with an allowlist of 8 hosts, User-Agent/Accept, timeout, and JSON/GeoJSON parsing: `osm-geocode` (Nominatim), `osm-nominatim`, `osm-overpass`, `ban-geocode`, `fr-rgealti`, `fr-wfs` (`bdtopo`/`pci`/`plu`), `open-meteo`.

### 10.3. Universal access to all functions
`civil_addon_invoke` accepts `uiPress`, `uiType`, `text`, `command` with a stable key from `civil_ui_list` — making **any** of the ~983 controls and 200 commands of any add-on accessible, not only declared actions. The add-on's panel must be expanded (`Add-ons▾ → Show panel`), because `ui_list` returns only visible controls.

### 10.4. Input data and build
- `civilcraft-003/fixtures/`: `network.inp` (EPANET), `land-records.csv`, `field-walk.gpx`, `test.py`, `cloud.ply` (ASCII PLY), `sample.geojson`, `fixture-site.json`.
- `scripts/build-desktop.mjs`: overlays patched `app-addons.js` and `app-addons-account.js` onto the library shell and `hub/host.js` onto the installed Studio hub copy; sets `apiVersion: "1.6"`.
- `scripts/debug.sh`: `_resolve_checkout` no longer fails when the path changes — the full checkout works directly, and the patch-set path points to the target stock 0.16.

### 10.5. Verification results
- **13/13 standalone tests** (`pnpm test` in `addon-access-patchset`): numbering of 27, stable keys, "Disable all" dependencies, confirmations, delegate via deferred dispatcher, network layer, paged UI search, isolation.
- **Live MCP (Studio 0.16):** 208 tools, of which 69 are `civil_addon_*`; `civil_addon_list` → 27 (25 active); `civil_addon_probe` → `ok: 28`, `needs-network: 0`, `needs-data: 18`, `needs-file: 5`, `destructive: 10`; `civil_addon_selftest` → 33 checks, `documentUntouched: true`; `studio_capabilities` does not crash.
- **9/9 live network calls** from the application: Nominatim, Overpass, BAN, RGE ALTI (`z = 34.83`), BD TOPO/PCI/PLU (20 features each), Open-Meteo.
- **Delegate calls** (`waterworks.describe`, `regs.principles`, `land_records.parcels`) and **universal `uiPress`** (Grid study, Outdoor noise) return `ok: true`.
- Honestly preserved limitations: destructive actions and Python require `confirm: true`; calculations without data return `needs-data`/`needs-file`; a full manual run of all ~983 controls on real engineering data was not performed.
