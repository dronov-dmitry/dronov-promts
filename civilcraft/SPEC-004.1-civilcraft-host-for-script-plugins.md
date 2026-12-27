# SPEC-004.1. CivilCraft Host: Implemented Infrastructure for ABI 1 Plugins

- **ID:** SPEC-004.1
- **Date:** 2026-12-27
- **Status:** implemented (`civilcraft` checkout + desktop build 0.16/0.17)
- **Scope:** CivilCraft host changes only (`app/`, `devshell/site/assets/js/`); plugin — `ТЗ-005.01`, bridge — `ТЗ-006`
- **Base:** CivilCraft 0.16 (Apache-2.0), infrastructure of ТЗ-003 (`window.ccAddonTools`, API 1.6)

---

## 1. Summary and boundaries

The host provides an ABI 1 plugin (`civilcraft-scripts`) with stable identification, a sandbox, a panel, a Markdown report window, private storage, a network allowlist, signed auto-update, topography writes into the project, and hot reload without restarting CivilCraft. Script logic and the commercial solver **do not live in the host**.

## 2. Modified host files

| File | What was implemented |
|---|---|
| `civilcraft/app/addons.js` | `AddonLoader` with ABI 1 (`checkPluginManifest`), discovery from `bundled`/`installed`/`shared`/`local`; local folder from `<copy>/app/local-addons.json` via `cadcraftDesktop.readFile` (blob URL, rewriting static `from './…'` and dynamic `new URL('./…', import.meta.url).href`); **newer Ed25519-verified installed version takes precedence** over disk; `reloadAddon(id)` (reread manifest, relink `localFiles`/`pkg.files`, `cc-addons-reloaded` event); `openAddonSettings(id)`; gear icons in the add-on row and panel header; `model.setTopography` and `model.current().file` |
| `civilcraft/app/addons/trust.js` | `TRUSTED_KEYS` + `ccs-2026-1` (public key of the feed and signed `.ccaddon.json`), `cc-addons-2026-1` preserved, `verifyPackage`, `readPackageJson`, `ed25519Verify` |
| `civilcraft/app/plugin-host/abi.js` | `CIVIL_HOST_ABI = 1`, `hostBinding`, `validateDescribe` (checks version/name/panel/functions) |
| `.../identity.js`, `failures.js`, `limits.js` | `host_id` (`cc-<32 hex>`), `instance_id`, `createTrustedClock`, failure log with plugin version, limit profiles `standard`/`extended` |
| `.../scripts.js`, `storage.js` | reading `.py` only from one selected debug folder (size/count limits), private storage keyed by `host_id`/`instance_id`/`addonId` |
| `.../net.js` | origin allowlist (added `https://api.open-meteo.com` for real elevations), `grantConsent()` (allowlisted net is always permitted), rate/size/timeout limits |
| `.../process.js` | isolated launch of a single binary with timeout and redaction (implemented, not used by the current plugin; reserved for ТЗ-006) |
| `.../updates.js` | `verifyUpdateFeed` (canonical `feedDigest`, Ed25519, ABI, `newerVersion`), `createUpdateManager` + `setStore`, `apply` with staging/backup/rollback and `verifyPackage` |
| `.../origin.js`, `auto-update.js` | origin from `~/.config/civilcraft-scripts-plugin/origin.json` (no URL in code); on startup checks the feed + signed `cadcraft-addon-package`, writes into `AddonLoader.packages`, raises priority, `reloadAddon()` |
| `.../reports.js` | `documentsDir()` (`<home>/Documents/civilcraft-scripts-report`, `grants.json`), `save` (silent, no dialogs, with `stat`/`mkdirp`/one-time `openFolderDialog` and fallback to localStorage), `latest`, **`forScript`** (report of a specific script `<stem>.md`), `saveAs` (on SAVE click → `saveDialog`) |
| `.../markdown.js` | theme-aware CSS, safe Markdown rendering without `innerHTML`, tables/lists/code/links, **SAVE / Copy / Close** buttons, `onSave`/`onClose`, tables-after-list protection, `z-index: 100000` |
| `.../index.js` | `installPluginHost` → `apiFor(addon)` (`host`, `store`, `scripts`, `net`, `process`, `updates`, `reports`, `report`, `openWindow`), `mountDescriptorPanel`, `injectPanelCss`, `setUpdateStore`, `autoUpdate`, forwarding `onClose` from `report.show` |
| `civilcraft/app/civilcraft.js` | `window.ccAddonModel = { current, read, setTopography }`: replacing points via `project.editPointTable(...)` in **one Undo step**, `rebuildDerived()`, `cc-addon-model-changed` event |
| `devshell/site/assets/js/app-addons.js` | boot `installPluginHost` before `AddonLoader`, `setUpdateStore(loader.packages)`, `autoUpdate(loader)`, `openSettings(id)`, `reload(id)`, `list()`, `installPackage()` |
| `.../app-addons-account.js` | check of local ABI 1 feed (`update.url` / origin), `localUpdates` block with `from → to` version and install command; `Everything is up to date` only when both Library and local are empty; redraw on `cc-addons-reloaded`, theme-aware panel |
| `.../app-settings.js` | `centerSettings()` on every open (and on resize), `showModal()` dialog |
| `scripts/build-desktop.mjs` (copy in the CivilCraft checkout) | `overrides`: `app-addons.js`, `app-addons-account.js`, `app-settings.js` are carried into the desktop build; `overrides` for shell-JS bypass the linked installed CSS |

## 3. Implemented requirements H1–H8

- **H1.** `host_id` (`cc-d77c0f26d…`) and a protected clock are exposed in `binding` / `api.host.now/clock`.
- **H2.** Manifest `abi: 1` + `describe()`; `checkPluginManifest` and `validateDescribe` reject foreign ABI and version mismatches on hot reload.
- **H3.** `api.scripts.configure/list/read` read only the selected debug folder; in debug mode `.py` are executed via the plugin's base64 debug VM (the host does not execute `.py`).
- **H4.** `api.ui.panelSection` + `describe().panel` (search/list), Markdown window with tables, Copy/SAVE/Close and `onClose` to return to Settings; HTML/JS from reports are not executed.
- **H5.** `api.store`, `api.net` (allowlist, rate/size/timeout), `api.host.limits`, `api.host.errors` (log in Activity); net consent for allowlisted origins is enabled by default.
- **H6.** `api.host.spawn` of one permitted binary with `process` consent and redaction — implemented, not used by the current plugin (deferred to ТЗ-006).
- **H7.** `registerDescriptorTools` publishes `describe()` functions via `window.ccAddonTools` with the `civil_addon_…` prefix; the "Assistant tools from add-ons" checkbox is preserved.
- **H8.** Signed `latest.json` feed + signed `cadcraft-addon-package`, `ccs-2026-1` in `TRUSTED_KEYS`, ABI gate, staging/backup/rollback, in-app auto-update on startup.

## 4. Additionally implemented beyond H1–H8

- **Hot reload** `reloadAddon(id)`: rereads the manifest from disk with `?ccs_reload=…`, recreates the blob URL for `source: 'local'` and relinks `source: 'installed'`, dispatches `cc-addons-reloaded`, after which Global → Add-ons and the scripts panel update synchronously.
- **Project writes from ABI 1**: `api.model.setTopography()` (via `window.ccAddonModel`) — one Undo step + `rebuildDerived()` + model-change event; a template for the future `setBridge` from ТЗ-006.
- **Local reports**: `api.reports.forScript()` lets the REPORT button open only the report of its own script; `save()` / `saveAs()` separate silent autosave from the explicit SAVE dialog.
- **Desktop CORS** (`site/backend/src/http/json.ts`, `index.ts`): `/v1/license/refresh` and other plugin endpoints allow local/custom CivilCraft origins (`cadcraft.localhost`, `localhost`, `127.0.0.1`, `cadcraft://`, `null`) with `credentials: false`; cookie endpoints remain protected by `sameOrigin()`.
- **Centering and themes**: Settings is always centered in dark/light themes, gear icons and reports are theme-aware.

## 5. What the host does NOT do

It contains no `.py`/Python VM and no closed plugin core (`ТЗ-005.01`); no bridge formulas, norms, or `bridge-core` private key (`ТЗ-006`); it does not change the `.civilcraft` format beyond ТЗ-001/003; it does not break the 27 existing add-ons.

## 6. Acceptance criteria (completed)

1. `host_id`, `trusted_clock`, `describe()`, and the ABI gate work; a foreign ABI is not loaded.
2. The debug folder is restricted to one selected directory; paths outside the allowlist, symlinks, and files over the limit are rejected.
3. The Markdown report renders tables/headings/lists, SAVE/Copy/Close work, HTML/JS are not executed, `onClose` returns to Settings.
4. `store`, `net`, limit profiles, and `plugin_failures` work and are visible in Activity.
5. `process` is isolated, timeout/redaction work.
6. Plugin tools pass through `ccAddonTools` and are revoked on deactivation.
7. The signed feed and package are verified, in-app auto-update and rollback work.
8. Regression: 27 add-ons, ТЗ-003, and the desktop build work.

## 7. Mandatory tests

- `host_id_stable_and_trusted_clock`
- `host_describe_abi_gate`
- `host_scripts_list_read_allowlist`
- `host_markdown_report_tables_no_html_exec_and_onclose`
- `host_plugin_storage_net_limits_and_failures`
- `host_plugin_process_spawn_timeout_and_no_secret_logs`
- `host_plugin_tools_through_ccaddontools`
- `host_signed_feed_package_and_rollback`
- `host_reload_addon_hot_and_global_addons_sync`
- `host_model_set_topography_single_undo`
