# PROMPT-HOST. Plugin hints in sandbox error popups

- **Recipient:** the BIMCraft repository (`BIMCraft-078`), host only.
- **Related specs:** ТЗ-079.21 (`Call fuel budget, M`), script 13 of `bimcraft-scripts`.
- **Problem:** on `all fuel consumed`, guest execution is aborted at the WebAssembly level
  (`Failed::halted`), so the plugin never gets to return either an `Err(...)` or a Markdown report.
  The popup message of the form
  `plugin 'bimcraft-scripts', function 'run_script': all fuel consumed: used 500.0 of 500.0 M fuel (100%) in 0 command(s), settings profile; ...`
  is assembled entirely in the host (`crates/plugin/src/runtime.rs`, `fuel_report` and substitution
  into the call error message), and contains no advice on what the user should do.

## Goal

Give plugins a way to declare hints up front (at load time) for host-generated sandbox error
messages and to have them substituted into the popup even when the guest has already been stopped.

## Proposed contract

In the `describe()` response (ABI 4+), a plugin may add an optional field:

```json
"error_hints": {
  "fuel": "Raise \"Call fuel budget, M\" in BIMCraft Scripts > Settings (the host caps it), ..."
}
```

- Keys are stable kinds from `failure_kind` (`"fuel"`, `"memory"`, `"trap"`, etc.).
- The value is a short English string, one line, no Markdown.
- The field is optional; old plugins do not send it, and their behaviour does not change.
- No ABI bump is needed: the host already stores the arbitrary JSON of the `describe()` response.

## What to change in the host

1. When loading a plugin, save `error_hints` from the `describe()` response alongside the
   plugin metadata (like `settings`/`panels`/`functions`).
2. In `crates/plugin/src/runtime.rs`:
   - in `fuel_report` (line ~417) and/or when assembling the final call error text
     (line ~727), append the hint for `kind == "fuel"` from `error_hints["fuel"]` of the loaded
     plugin, **without overwriting** the existing text
     (`used … of … M`, `last step cost …`, `estimated fuel to finish ≈ …` /
     `no progress reported, so no estimate is available`);
   - format: a separate line with the prefix `hint: ` or via `; hint: ...`;
   - the hint is also added when `progress` is absent (`done == 0`).
3. If desired — a common fallback hint for plugins without `error_hints`:
   `set the plugin's call fuel budget in Manage > Plugins if the host allows it, or reduce the work per call`.

## Plugin `bimcraft-scripts` (already prepared)

In `crates/plugin/src/describe.rs`, the field `error_hints.fuel` was added with the text:

> Raise "Call fuel budget, M" in BIMCraft Scripts > Settings (the host caps it),
> or reduce the work per batch / split it with @next. In debug mode compiling the
> script also spends fuel; switch Scripts mode to embedded for large scripts.

The current host simply ignores this key; once the host is patched, the hint will start
appearing directly in the popup message about fuel exhaustion.

## Acceptance criteria

1. With an artificially low budget, a call to `bimcraft-scripts` 1.4.20+ in `mode: debug`
   shows a popup that contains both the full text `all fuel consumed: used …` and
   `hint: Raise "Call fuel budget, M" …`.
2. For a plugin without `error_hints`, the host error text does not change (or receives
   only the common fallback hint).
3. Other sandbox error kinds (`memory`, `trap`) receive a hint too when the corresponding
   key is present in `error_hints`.
4. The host's `cargo check` / `cargo clippy` pass; tests are not run without a request.