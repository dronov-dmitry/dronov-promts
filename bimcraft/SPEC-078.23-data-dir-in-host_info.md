# PROMPT-HOST. Exact plugin data folder path in `host_info()`

- **Recipient:** the BIMCraft repository (`BIMCraft-078`), host only.
- **Related tasks:** ТЗ-079.20 / ТЗ-079.21, script 13 of `bimcraft-scripts` (ABI 6 `file_io`).
- **Problem:** ABI 6 allows `bimcraft.file_read`/`file_write` only inside the plugin's own
  data folder (`file_root()` in `crates/plugin/src/runtime.rs`), but the script cannot
  learn its absolute path: `host_info()` does not return it, and the VM has no environment
  variables (`BIMCRAFT_PLUGINS`, `XDG_CONFIG_HOME`, `%APPDATA%`) and no filesystem besides ABI 6.
  Therefore script 13's report is forced to print the placeholder `<plugins>/.data/bimcraft-scripts/`
  and the assumption `~/.config/bimcraft/plugins/...`, which is wrong when the plugins folder
  is remapped or the config is non-standard.

## Goal

Give the script the exact absolute path to its own data folder, so the report always prints
the real file path and a ready-to-run copy command without guessing.

## Proposed contract

Add the following key to the `host_info()` dictionary (`crates/plugin/src/runtime.rs`, function `host_info`):

- `"data_dir"` — a string with the absolute path to the current plugin's data folder
  (the same path as `file_root()` / `state.data.dir()`), **only** when
  `state.abi >= 6 && state.files && state.data.is_some()`; otherwise the key is absent or `null`;
- the path has no trailing separator and uses the OS-native separator (`/` or `\`);
- the key is read-only and does not expose paths outside the data folder.

Example in the response:
```json
"data_dir": "/home/kat/.config/bimcraft/plugins/.data/bimcraft-scripts"
```

## What to change in the host

1. In `runtime.rs::host_info()`, next to `"file_io": state.abi >= 6 && state.files`, add:
   ```rust
   "data_dir": (state.abi >= 6 && state.files)
       .then(|| state.data.as_ref().map(|d| d.dir().to_string_lossy().into_owned()))
       .flatten(),
   ```
   (if needed, synchronize it with how `file_root()` creates the directory).
2. No `Call` permissions, ABI or manifest changes are needed: `host_info()` is already available to all scripts.
3. In `docs/areas/plugins.md` (the ABI 6 / `host_info` section), document the `data_dir` key.

## Plugin `bimcraft-scripts` (already prepared)

Script 13 reads `info.get("data_dir")` and, if the key is present, prints in the report:

```
File location: <data_dir>/<file name>
Command to copy the .ded file next to the .bimc project (Linux/macOS):
  cp "<data_dir>/<file name>" "<.bimc folder>/"
```

On an old host without `data_dir`, the previous fallback with `<plugins>` and
`~/.config/bimcraft/plugins/...` is kept — behaviour does not break.

## Acceptance criteria

1. On an ABI 6 host with the `files` permission granted, a call to `host_info()` from the script
   returns `data_dir` with the exact absolute path of the `.data/bimcraft-scripts` folder.
2. Script 13's report prints this path without placeholders and a `cp` command with the real
   source; for `BIMCRAFT_PLUGINS`/`XDG_CONFIG_HOME` the path matches the actual one.
3. Without the `files` permission or on ABI < 6 the key is absent, and the script uses the fallback branch.
4. The host's `cargo check` / `cargo clippy` pass; tests are not run without a request.