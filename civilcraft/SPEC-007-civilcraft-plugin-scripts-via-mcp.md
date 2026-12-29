# SPEC-007. CivilCraft Host Rework for Reading, Running and Verifying Plugin Scripts via MCP

| Field | Value |
| --- | --- |
| Number | SPEC-007 |
| Date | 2026-12-29 |
| Status | Draft for review |
| Object of rework | CivilCraft host (`cadcraft-studio --app=civilcraft`), its plugin subsystem and the official MCP bridge `@getcadcraft/mcp` |
| Target plugin | `civilcraft-scripts` (update source `https://civilcraft-scripts.pages.dev`, config `~/.config/civilcraft-scripts-plugin/`) |
| Consumer | OpenCode via MCP servers `civilcraft` / `civilcraft-window` |
| Related documents | `001_ProjectRoad.md`, `002_HowTo.md`, `ТЗ-005.01` (civilcraft-scripts plugin and bridge), `ТЗ-005.02` (building placement script), `ТЗ-006` (bridge parametric solver) |

---

## 1. Purpose and rationale

The OpenCode agent can currently manage CivilCraft via MCP (269 tools: site, points, surfaces, layout, volumes, LandXML 1.2, drawings, IFC), but **cannot work with scripts of its own `civilcraft-scripts` plugin**:

- `files_list` returns only file names inside the allowed folder `~/Documents/ArtCraft/Agents` and **does not read content**;
- `script_run` executes only inline code passed in the argument (`.scr`/AutoLISP for drawing, CraftScript/Lua/Python for part in sealed sandbox without files and network) and **does not know plugin scripts**, does not accept their parameters and does not return their reports;
- there are no tools that list installed plugins and their scripts, read script source code, show its parameter schema, run it as a registered plugin command, read generated `.md`/`.csv`/`.json` reports and check correctness of operation.

As a result, the `civilcraft-scripts` plugin (topography scripts by coordinates, building placement on surface, bridge solver, billing and others) is practically "invisible" to the agent, and reports in `~/Documents/civilcraft-scripts-report/` (`02_topo_from_coords.md`, `02_topo_from_coords.csv`, `03_house_on_surface.md` and others) have to be read manually outside MCP.

**Goal**: rework CivilCraft host and its MCP bridge so that via MCP it is possible in full cycle:
1) see the list of installed plugins and all scripts of plugin `civilcraft-scripts`;
2) read the content of any plugin script (source code, manifest, parameters);
3) get the parameter schema, fill it and run the script via MCP;
4) read and compare script reports;
5) verify script operation (run on reference data, get PASS/FAIL/WARNING and log).

This makes `civilcraft-scripts` a full-fledged participant in the road pipeline from `002_HowTo.md` on par with `qgis`, `freecad`, `open-infra` and `openswmm`.

---

## 2. Object and architecture of the rework

```text
OpenCode (MCP client)
   │  stdio / connect
   ▼
@getcadcraft/mcp  (civilcraft / civilcraft-window)
   │  extension of plugin toolset
   ▼
CivilCraft host (cadcraft-studio --app=civilcraft)
   ├── Plugin Registry   ← plugin manifests (civilcraft-scripts and others)
   ├── Plugin File Access (read-only, whitelist, secrets prohibited)
   ├── Plugin Script Runner (params → execution → undo step → artifacts)
   ├── Report Store      (~/Documents/civilcraft-scripts-report/)
   └── Verification Engine (fixtures, baselines, control values)
```

**Both host and bridge must be changed**:
- host opens plugin subsystem (registry, file reading, run, reports, checks) via internal RPC/control channel;
- `@getcadcraft/mcp` publishes these capabilities as new MCP tools and resources, preserving all 269 existing tools without signature changes (backward compatibility).

Current integration points on the machine:
- running host: `/home/kat/.local/share/civilcraft-desktop-debug/bin/cadcraft-studio --app=civilcraft`;
- bridge server: `~/.config/opencode/mcp/civilcraft/node_modules/@getcadcraft/mcp/mcp/server.mjs` (version 0.16.0, started with `--root /home/kat/Documents/ArtCraft/Agents --allow read,edit,save,export` and separate `connect` mode);
- plugin config: `~/.config/civilcraft-scripts-plugin/origin.json` (`{"origin": "https://civilcraft-scripts.pages.dev"}`), `update-key.pem`, `backups/` directory;
- plugin reports directory: `~/Documents/civilcraft-scripts-report/`.

---

## 3. Terms

| Term | Definition |
| --- | --- |
| **Plugin** | Installed CivilCraft extension package with manifest, script directory and reports directory (e.g. `civilcraft-scripts`) |
| **Plugin manifest** | `plugin.json` file (or equivalent) describing id, version, scripts, parameter schemas, reports directory and access policies |
| **Plugin script** | Executable plugin file (`.py`, `.js`, `.mjs`, `.lua`, `.scr`, `.lisp`, `.craft`), registered in manifest with entry point and parameter schema |
| **Parameter schema** | JSON Schema of script input values (types, required, units, defaults, enumerations) |
| **Script report** | Result file of script run (`.md`, `.csv`, `.json`, `.pdf`) in plugin reports directory |
| **Script verification** | Running script on a reference set of input data with result comparison against baseline and PASS/FAIL/WARNING output |
| **Fixture** | Reference set of input data and expected results for script verification |

---

## 4. Functional requirements

### FR-1. Plugin registry and script list

| ID | Requirement |
| --- | --- |
| FR-1.1 | Host maintains a registry of installed and active plugins reading their manifests at startup and on plugin update. |
| FR-1.2 | New tool `plugins_list()` returns: `id`, `name`, `version`, `origin`, `path`, `enabled`, `scriptsCount`, `reportsDir`, `hostVersion`. |
| FR-1.3 | New tool `plugin_describe(plugin)` returns full manifest: description, version, script list, access policies, reports directory, dependencies, signature/update status. |
| FR-1.4 | New tool `plugin_scripts_list(plugin, folder?, extension?, tag?, recursive=true, limit=200)` returns script list with fields: `id`, `name`, `relativePath`, `language`, `entryPoint`, `version`, `hasSchema`, `hasTests`, `lastRunAt`, `lastStatus`, `sha256`. |
| FR-1.5 | For `civilcraft-scripts` by default the list must include all plugin scripts (including `02_topo_from_coords`, `03_house_on_surface`, bridge solver scripts, billing, build/publish), without manual repository path specification. |
| FR-1.6 | Tool `plugin_directory_tree(plugin, folder?, maxDepth=3)` returns plugin directory tree (except secrets and `.git`). |

### FR-2. Reading script contents and plugin files

| ID | Requirement |
| --- | --- |
| FR-2.1 | `plugin_file_read(plugin, path, startLine?, endLine?, maxChars=60000)` returns file text with line numbers and metadata (`size`, `lines`, `encoding`, `sha256`). Path is relative to plugin root; absolute paths accepted only within registered root. |
| FR-2.2 | `plugin_file_search(plugin, query, folder?, glob?, regex=false, limit=50)` searches script contents and returns `path`, `line`, `snippet`. |
| FR-2.3 | `plugin_file_info(plugin, path)` returns size, modification time, line count, hash, type. |
| FR-2.4 | Read-only access; no write tools to plugin directory exist. Attempt to exit root via `..` or symlink rejected with clear error. |
| FR-2.5 | Secrets and private files never read under any requests: `update-key.pem`, `*.pem`, `*.key`, `.env`, `billing-secrets.sh`, billing/token files, `backups/*` (backup listing allowed by name only). Denied paths list set in manifest (`denyRead`). |
| FR-2.6 | Limit per file — 2 MB; binary files return metadata and refusal with type indication. UTF-8 encoding, RFC line endings preserved. |
| FR-2.7 | Reading sources does not require launching CivilCraft GUI: works through headless host control channel. |

### FR-3. Running plugin scripts via MCP

| ID | Requirement |
| --- | --- |
| FR-3.1 | `plugin_script_schema(plugin, script)` returns JSON Schema of script parameters: fields, types, required, defaults, units, allowed values, description. |
| FR-3.2 | `plugin_script_validate(plugin, script, params)` validates filling **before run** and returns list of errors/warnings with field indication (including units and CRS check for road scripts). |
| FR-3.3 | `plugin_script_presets(plugin, script)` returns saved parameter presets (run profiles) if present in manifest or plugin config. |
| FR-3.4 | `plugin_script_run(plugin, script, params, mode="preview"|"run", timeoutSec=120, confirmEdit=false)` runs script in CivilCraft context and returns `{ok, runId, stdout, stderr, artifacts[], reportPath, undoStep, durationMs, hostVersion, pluginVersion}`. |
| FR-3.5 | `preview` mode (`dry_run`) performs everything except model/file changes and shows what would be created or changed. |
| FR-3.6 | Running a script that changes model or files creates **one undo step** labeled `Assistant: run <plugin>.<script>` and requires `confirmEdit=true` when `--allow` policy lacks `edit` right. |
| FR-3.7 | Script gets access to open CivilCraft model (points, surfaces, alignments, parcels, pipes) via official host API, as well as to input files in allowed folder `~/Documents/ArtCraft/Agents`; network and arbitrary paths access — by `allow`/`deny` policy. |
| FR-3.8 | Cancel/timeout support: exceeding `timeoutSec` interrupts process, returns partial log and leaves no "hanging" model locks; run history written to journal. |
| FR-3.9 | Existing `script_run` tool preserved for backward compatibility; optionally it may call registered scripts by `plugin.script`, but does not break current `.scr`/Lisp/CraftScript scenarios. |
| FR-3.10 | Run result tied to report: `runId` set in report metadata so `plugin_report_read` returns which run produced it. |

### FR-4. Reading script reports

| ID | Requirement |
| --- | --- |
| FR-4.1 | `plugin_reports_list(plugin?, script?, since?, limit=100)` lists reports in plugin `reportsDir` with fields `path`, `script`, `runId`, `format`, `size`, `createdAt`, `status`. |
| FR-4.2 | `plugin_report_read(path)` returns report content: for `.md`/`.txt`/`.json` — text and parsed key fields; for `.csv` — header and rows (with pagination); for `.pdf` — extracted text if parser available, otherwise metadata and file link. |
| FR-4.3 | `plugin_report_summary(path)` returns summary: status, control values (e.g. excavation/fill volumes, area, point count), warnings, Problems list. |
| FR-4.4 | `plugin_report_diff(a, b)` compares two reports (by tabular/numeric fields) and shows delta — to check impact of parameter changes. |
| FR-4.5 | Reports directory configured in manifest (`reportsDir`); default for `civilcraft-scripts` — `~/Documents/civilcraft-scripts-report/`. Report reading does not require GUI launch. |

### FR-5. Script operation verification

| ID | Requirement |
| --- | --- |
| FR-5.1 | `plugin_script_check(plugin, script, fixture?)` performs verification: checks file presence, schema, dependencies, reference fixture; with fixture runs script in `preview`/isolated mode and compares result with baseline. |
| FR-5.2 | `plugin_self_test(plugin)` checks all plugin scripts and returns table: `script`, `status (PASS/FAIL/WARNING/SKIPPED)`, `checks[]`, `deviation`, `reason`, `version`. |
| FR-5.3 | Baseline comparison by control values and tolerances (not only byte-by-byte): for numeric reports `tolerance` set, for CSV — comparison by key columns, for Markdown — by sections/values. |
| FR-5.4 | Each check saved to journal with plugin version, host version, script hash and time; journal access — `plugin_check_history(plugin, script?, limit=50)`. |
| FR-5.5 | Without fixture status — `WARNING: no fixture`, not `PASS`; script without parameter schema gets `WARNING: no params schema`. |

### FR-6. Integration with OpenCode MCP and road pipeline

| ID | Requirement |
| --- | --- |
| FR-6.1 | All new tools available in already configured `civilcraft` server without changing OpenCode config (package `@getcadcraft/mcp` update or host control protocol). |
| FR-6.2 | New tools work both in headless mode (`civilcraft` without window) and via bridge to running window (`civilcraft-window`). |
| FR-6.3 | Add MCP resources `plugin://<plugin>/manifest`, `plugin://<plugin>/scripts`, `plugin://<plugin>/reports` and prompt template `plugin_workflow` (read schema → fill → run → read report → verify). |
| FR-6.4 | Ensure compatibility with `window-mcp-gate.ts`: while host unavailable, server shows `Disabled`, not `Error`. |
| FR-6.5 | **Target integration scenario** (`002_HowTo.md`, stages 1, 4, 5, 7, 9): agent via MCP lists `civilcraft-scripts` scripts, reads `02_topo_from_coords` and `03_house_on_surface`, gets their schemas, runs with parameters from `001_road_to_mandalay/input/`, reads `.md`/`.csv` reports, runs `plugin_script_check`, exports LandXML 1.2 and passes it to QGIS/Open Infra. |

---

## 5. Plugin manifest requirements (extension)

Host and bridge must support extension of `civilcraft-scripts` manifest (without breaking current plugin operation):

```json
{
  "id": "civilcraft-scripts",
  "name": "CivilCraft Scripts",
  "version": "1.0.0",
  "origin": "https://civilcraft-scripts.pages.dev",
  "reportsDir": "~/Documents/civilcraft-scripts-report",
  "allowedReadRoots": ["<plugin root>"],
  "denyRead": ["update-key.pem", "*.pem", "*.key", ".env", "billing-secrets.sh", "backups/*"],
  "undoPolicy": "per-run",
  "scripts": [
    {
      "id": "02_topo_from_coords",
      "name": "Topography from coordinates",
      "entry": "scripts/02_topo_from_coords.py",
      "language": "python",
      "paramsSchema": "schemas/02_topo_from_coords.json",
      "presets": "presets/02_topo_from_coords.json",
      "reports": ["02_topo_from_coords.md", "02_topo_from_coords.csv"],
      "fixture": "tests/fixtures/02_topo_from_coords",
      "tolerance": { "elevationM": 0.01, "volumeM3": 0.5 },
      "tags": ["terrain", "topography", "road"]
    }
  ]
}
```

If a field is missing, host outputs `WARNING` and does not block listing/reading (degradation by levels: manifest → auto-detection of script files by extensions → only names list).

---

## 6. Non-functional requirements

| Indicator | Requirement |
| --- | --- |
| Performance | `plugins_list` and `plugin_scripts_list` < 500 ms; `plugin_file_read` up to 2 MB < 1 s; `plugin_file_search` over plugin repository < 2 s |
| Backward compatibility | All existing 269 CivilCraft MCP tools preserve signatures and behavior |
| Security | No new tool allows writing to plugin source directory; secrets not exposed; destructive runs confirmed and have undo step |
| Logging | Each read/run/check call written to audit journal: time, tool, plugin, script, status, version, hash |
| Platform | Linux (Zorin OS 18.2 / Ubuntu 24.04, x86_64), host runtime and `@getcadcraft/mcp` without mandatory GUI for reading and checks |
| Encoding and formats | UTF-8; MD, CSV, JSON, TXT, PDF (text extraction), LandXML 1.2, DXF/DWG on export |
| Limits | Max 10,000 files in listing, 2 MB per file, 120 s default run (configurable), 50 search results |

---

## 7. Acceptance criteria

- [ ] `plugins_list` shows `civilcraft-scripts` with correct version, path and script count.
- [ ] `plugin_scripts_list(plugin="civilcraft-scripts")` returns **full plugin script list** with paths, language, hash and schema/tests presence flags.
- [ ] `plugin_file_read` returns source code of selected script (e.g. `02_topo_from_coords`) with line numbers; attempt to read `update-key.pem` or `billing-secrets.sh` rejected; exit from plugin root rejected.
- [ ] `plugin_script_schema` returns valid JSON Schema; `plugin_script_validate` catches wrong type/unit before run.
- [ ] `plugin_script_run(..., mode="preview")` does not change model and files, returns action plan; `mode="run"` creates one undo step and returns `reportPath`.
- [ ] `plugin_reports_list` and `plugin_report_read` read `02_topo_from_coords.md`, `02_topo_from_coords.csv`, `03_house_on_surface.md` via MCP; report `runId` matches run.
- [ ] `plugin_script_check` and `plugin_self_test` output PASS/FAIL/WARNING with control values and journal; without fixture status `WARNING`, not `PASS`.
- [ ] All new tools visible in `opencode mcp list` / `/mcps`, work after OpenCode restart and do not break 269 existing tools.
- [ ] Integration test from FR-6.5 passed fully: from script list to verified report and LandXML transfer to QGIS.
- [ ] Audit journal contains records of all reads, runs and checks with plugin and host versions.

---

## 8. Development procedure

1. **Stage A — Registry and reading (FR-1, FR-2)**: manifest, `plugins_list`, `plugin_describe`, `plugin_scripts_list`, `plugin_file_read/search/info`, `denyRead` policies and path check. Result: agent sees and reads all `civilcraft-scripts` scripts.
2. **Stage B — Parameters and run (FR-3)**: `plugin_script_schema/validate/presets/run`, preview, undo, timeouts, journal.
3. **Stage C — Reports (FR-4)**: `plugin_reports_list/read/summary/diff`, `runId` binding.
4. **Stage D — Verification (FR-5)**: fixtures, control values, `plugin_script_check`, `plugin_self_test`, `plugin_check_history`.
5. **Stage E — Integration (FR-6)**: `plugin://` resources, `plugin_workflow` prompt, end-to-end test with road pipeline `002_HowTo.md`, `@getcadcraft/mcp` update.

---

## 9. Risks and limitations

| Risk | Mitigation |
| --- | --- |
| Arbitrary plugin code execution on behalf of user | `allow` policies, `edit/save` confirmation, preview mode, separate audit journal, timeout and cancel |
| Secret leakage (update signing key, billing) | Strict `denyRead` at host **and** bridge level, denial test in acceptance |
| Plugin and host version mismatch | Each tool returns `hostVersion` and `pluginVersion`; on mismatch — warning |
| Missing manifest/schema for old scripts | Degradation: auto file detection, `WARNING` instead of `PASS`, manual parameter filling from script description |
| Model lock by long script | `timeoutSec`, forced process termination, undo step rollback on failure |
| Bridge `--root` limited to `~/Documents/ArtCraft/Agents` | Plugin reading goes through **new host tools**, not `files_list`; `--root` change not required |

---

## 10. Appendix. Expected calls from OpenCode

```text
Show installed CivilCraft plugins and full list of civilcraft-scripts scripts;
read source code of script 02_topo_from_coords and its parameter schema.
Then check parameters for ~/Documents/ArtCraft/Agents/points.csv,
run script in preview mode, and after confirmation — in normal mode,
read 02_topo_from_coords.md and 02_topo_from_coords.csv,
call plugin_script_check and report PASS/FAIL status with control values.
```

Equivalent MCP call sequence:

```text
plugins_list()
plugin_describe("civilcraft-scripts")
plugin_scripts_list("civilcraft-scripts")
plugin_file_read("civilcraft-scripts", "<path to 02_topo_from_coords>")
plugin_script_schema("civilcraft-scripts", "02_topo_from_coords")
plugin_script_validate("civilcraft-scripts", "02_topo_from_coords", { ... })
plugin_script_run("civilcraft-scripts", "02_topo_from_coords", { ... }, mode="preview")
plugin_script_run("civilcraft-scripts", "02_topo_from_coords", { ... }, mode="run", confirmEdit=true)
plugin_reports_list("civilcraft-scripts", script="02_topo_from_coords")
plugin_report_read("<reportPath>")
plugin_script_check("civilcraft-scripts", "02_topo_from_coords")
plugin_self_test("civilcraft-scripts")
```
