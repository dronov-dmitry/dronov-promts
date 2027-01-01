# 078-20. BIMCraft (host): file output for plugins and optional local HTTP

- **Recipient:** the original BIMCraft repository (not the reference copy `BIMCraft-078/`, not `stabileo/`, not `App_33_bimcraft_plugin_scripts/`).
- **Status:** task for a separate session.
- **Related prompts:** `PROMPT-02` — `App_33_bimcraft_plugin_scripts`, script 13, wooden structures, Stabileo; `PROMPT-03` — stabileo local acceptance, `ded` and frame calculation.
- **Reason:** plugin script 13 of `bimcraft-scripts` must save the computed `.ded` file (JSON in Stabileo format) built from the current BIMCraft model. Currently this is impossible: ABI 5 does not export file host functions, and `command("save", …)` writes only project/export formats. For direct submission to Stabileo at `http://localhost:4000`, a permitted local HTTP is additionally missing.

## 0. Rules

- Work in the actual BIMCraft repository;
- Code, comments, error messages — in English; documentation and prompts for the user — in Russian.
- Do not run `cargo build` and tests without a direct request from the user; `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check` are allowed.
- Do not break ABI 1–5: old plugins (including `bimcraft-scripts` 1.4.15 ABI 5) must keep working. Introduce new features under a new ABI or under an explicit manifest flag, with a host-side check.
- No secrets and no arbitrary disk access: all file operations only under the `files` permission, in a controlled root and with caps.

## 1. What was established in the code survey

- `crates/plugin/src/runtime.rs`:
  - `const HOST: [&str; 13]` (lines 77–88): `execute`, `log`, `info`, `update_check`, `update_apply`, `settings`, `scripts_list`, `scripts_read`, `http`, `storage_get`, `storage_set`, `storage_remove`, `instance_id`; `HOST_BEFORE_5 = 8`. There are no file functions.
  - `request()` calls `needs_files(cmd, params)` → `engine::touches_files(cmd, params)` and requires the `files` permission for commands with file access; it then calls `session.execute`.
  - `host_http()` and `check_http_url()` (lines ~1126, ~1219): only `https://` is allowed; the host must be in the manifest's `net.hosts`; `http://`, `127.0.0.1` and undeclared hosts are rejected.
  - `Limits::DEFAULT` = 500 M fuel / 5000 commands; `MAX_HTTP_CALLS = 3` per call.
- `crates/plugin/src/lib.rs`: `permission_granted(id, "files")`, `Call::files` is computed from the manifest and the user's consent; Settings store the debug-scripts folder and the permissions in `state.json`.
- `crates/core/src/engine.rs`: `check_save_path()` (~line 2234) allows only `.bimc`, `.bimcraft`, `.json` (BIMCraft project), `.bimt`, `.bimb`, `.ifc`, `.glb`, `.pdf`, `.svg`, `.png`; there is no general text-file write. `dry_run_refuses()` forbids file commands in dry run.
- `bimcraft-plugin-vm-python/crates/vm/src/host.rs`: the `Host` trait **already** declares `read_text`, `write_text`, `list_dir`, `exists`; the implementation in `crates/plugin/src/lib.rs` returns `FileFailure::denied("the host ABI exports no file functions…")`.

## 2. Required host changes

### 2.1. File access for the plugin (mandatory part)

1. Introduce **ABI 6** (or another agreed way to enable new host imports only for new plugins), keeping `new_for(abi, bytes)` and the list of allowed imports for ABI ≤ 5 unchanged.
2. Add host functions to `HOST` (names to be aligned with the plugin SDK):
   - `bimcraft.file_read` — JSON request `{"path": "..."}`, response `{"ok": true, "text": "..."}`;
   - `bimcraft.file_write` — JSON request `{"path": "...", "text": "..."}`, response `{"ok": true}`;
   - if needed, `file_list` / `file_exists` with the same scheme.
3. Limits on both functions:
   - access only if `files` is in the manifest **and** the user granted it in Settings (`Call.files == true`);
   - root — the plugin data folder / the output folder chosen by the user in the plugin Settings (not the debug-scripts folder "read-only only"); absolute paths, `..`, symlinks outside the root — rejected with a clear code `permission_denied`;
   - caps: no more than 8 MiB per file and 32 MiB total per call (configurable constants next to `MAX_REPLY`); exceeding — `file_too_large`;
   - the directory is not created automatically: a missing directory is `parent_missing`; overwriting an existing file is allowed by default, but the script must pass the path explicitly;
   - add the flag `file_io: true` to `host_info()` (and, if desired, the root name/mode, without leaking private paths) so that script 13 can check host support before calling.
4. Update `crates/plugin-sdk/src/lib.rs`: ABI constant = 6, declarations of the new imports, helpers for `"bimcraft.file_read"` / `"bimcraft.file_write"`; keep the SDK buildable for ABI 5.
5. Alternative or addition (at the maintainer's choice): add a core command `write_text_file` / `export_text` with the `Files::Write` label and a `touches_files` check so that the built-in VM `write_text`/`read_text` work through `bimcraft.execute`. In that case, items 2–3 are implemented in `crates/core/src/engine.rs` with the same path sandbox, and `dry_run_refuses` continues to forbid writing in dry run. The plugin prompt is adapted to the chosen variant.

## 3. Acceptance criteria

1. ABI 5 and older work as before; `bimcraft-scripts` 1.4.15 loads unchanged.
2. An ABI 6 plugin with `files` can write a `.ded` text file (~100–300 KiB) to the user-chosen folder and read it back; without the `files` permission it gets a predictable error.
3. Attempts to escape the root (`../`, `/etc/...`, a symlink outward), exceed the size cap, or write to a nonexistent directory are rejected with an English error message and do not corrupt the session/model.
4. Dry run neither creates nor overwrites files.
5. `host_info()` reports `file_io` (and `local_http` if implemented); `cargo check` and `cargo clippy` pass; tests are not run without a direct request.