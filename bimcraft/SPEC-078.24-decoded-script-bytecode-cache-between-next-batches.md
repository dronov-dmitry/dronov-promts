# PROMPT-HOST. Reusing a script's decoded bytecode across `@next` batches

- **Recipient:** the BIMCraft repository (`BIMCraft-078`), host only.
- **Related tasks:** ТЗ-079.20 / ТЗ-079.21, script 13 of `bimcraft-scripts` (multi-batch `@next`).
- **Problem:** every `@next` batch is a separate `bimcraft_run` plugin call. The host creates a
  new `Store` from `PluginInstance.module` and runs the guest again. Inside the guest
  `run_precompiled_source` (`crates/plugin/src/lib.rs`) calls `Module::decode(script.bytecode)`
  for the ~150 KB bytecode every time. On a real machine this costs ~100 M fuel and several
  seconds **per batch** (with 21 batches — ~2 G fuel and tens of seconds just decoding the same
  unchanged bytecode).

## Goal

Do not decode the same script bytecode again on every `@next` continuation, without breaking
call isolation and recovery after traps.

## Proposed solution (optional, in order of preference)

### Option A — reusing the plugin's `Store` across calls

In `crates/plugin/src/runtime.rs`, store the `Store` together with `PluginInstance`
(or in `Plugins`) and update only the call data in `HostState` between calls:
`limits`, `progress`, `selection`, `files`, `net`, `data`, `session`, `call_log`.
Then the guest can keep the decoded `Module` in a static cache keyed by the bytecode hash
and take it from there on repeat calls without `Module::decode`.

Mandatory conditions:
- on any trap / out-of-fuel / timeout the `Store` is **recreated** (do not use potentially
  corrupted memory and do not carry state between sessions);
- when `plugin.wasm` changes / the plugin version changes, the `Store` is recreated;
- `HostState` must not leak from the previous call (`trace`, `calls`, `file_bytes`,
  `progress_done` are reset), and `progress` comes from the current `Session`;
- the guest cache is keyed by the bytecode hash only; on a mismatch decoding happens again.

### Option B — caching the decoded module on the host side with a new ABI method

If reusing the `Store` is unacceptable for isolation: the host caches the
decompiled/decompressed bytecode in memory keyed by `(plugin_id, script_id)` and passes it to
the guest through a new host call (`bimcraft.script_bytecode`), or provides an opaque handle
of the decoded module for the VM (ABI 7). Option B requires an ABI contract change; Option A does not.

## Plugin `bimcraft-scripts`

With Option A, in `crates/plugin/src/lib.rs` add a static cache
`static DECODED: Mutex<Option<(u64, Module)>>` in `run_precompiled_source` and
`run_source`: the key is a fast bytecode hash; on a match `Module::decode` is not called.
On a host without `Store` reuse the cache simply does not fire (the `Store` is recreated), and behaviour does not change.

## Acceptance criteria

1. With 21 `@next` batches of script 13, `Module::decode` runs once (or each batch costs
   ~100 M fuel less); the `.ded` is identical to the single-batch run, one connected component.
2. After a trap / out-of-fuel / a plugin version change, the `Store` is recreated and state
   from the previous call does not leak; scripts 01–12 work as before.
3. The host's `cargo check` / `cargo clippy` pass; tests are not run without a request.