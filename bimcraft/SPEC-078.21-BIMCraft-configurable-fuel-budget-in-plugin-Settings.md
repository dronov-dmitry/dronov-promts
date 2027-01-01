# PROMPT-HOST. BIMCraft: configurable fuel budget in plugin Settings

- **Recipient:** the original BIMCraft host repository (the reference copy `BIMCraft-078/` is read-only).
- **Status:** task for a separate session; optional relative to the script 13 fix, but it removes the one-off 500 M fuel limit for heavy scripts without rewriting all plugins.
- **Related prompt:** `ПРОМТ-ПЛАГИН-бюджет-в-Settings.md` (declares a field in the manifest and uses `host_info().limits`).

## 0. Rules

- Code, comments, error messages — in English; prompts/documentation — in Russian.
- Do not run `cargo build` and tests without a direct request; `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check` are allowed.
- Do not change the behaviour of ABI 1–6, `describe`, the shared `Limits::DEFAULT`, or the hang protection (`MAX_BATCH`); settings apply only to the calls of the plugin that sets them.

## 1. Current state in the code (surveyed)

- `crates/plugin/src/runtime.rs`:
  - `Limits { fuel: u64, commands: usize, profile: &'static str }` (lines ~55–65): `DEFAULT` = 500 M fuel / 5000 commands (`profile: "default"`), `DESCRIBE` = 50 M / 0.
  - `invoke_call_with_batch()` sets `store.set_fuel(budget.fuel)` (~line 582) and passes `limits: budget` into `HostState`; `host_info()` (~line 936) already exposes `state.budget` to the script under the key `"limits"`.
  - `MAX_BATCH = 30 min` — a hang guard, not replaced by fuel.
- `crates/plugin/src/lib.rs`:
  - when registering each plugin command function `let limits = runtime::Limits::DEFAULT;` (~line 852) is captured **outside** the `run` closure;
  - inside `run` (~line 867) `settings: plugins.plugin_settings(&plugin_id)` is read — that is, settings are already available at call time, but the limit does not depend on them.
- `crates/plugin/src/manifest.rs:143`: `Settings { title, description, fields: Vec<Value>, scripts }` — the field schema is already declared by the plugin and drawn in the Settings window (`crates/ui-egui/src/plugins.rs:251, 1413`).
- `set_plugin_settings()` (~line 716) saves a `BTreeMap<String, Value>` in `state.json` (installation settings, not project or secrets).

## 2. Required changes

### 2.1. Computing the limit from settings on every call

1. Add a constructor/function to `runtime::Limits`, e.g.:
   `pub fn from_settings(fuel_m: Option<u64>) -> Limits` (or `Limits::from_plugin_settings(&Value)`), returning:
   - `DEFAULT` if the field is missing/invalid;
   - `Limits { fuel: clamp(fuel_m * 1_000_000), commands: DEFAULT_COMMANDS, profile: "settings" }` if it is set.
2. In `crates/plugin/src/lib.rs`, move the computation of `limits` **inside** the `run` closure: take a snapshot of `plugins.plugin_settings(&plugin_id)` once, pass it both to `limits: runtime::Limits::from_plugin_settings(&settings)` and to `Call.settings` (currently ~line 867). Registering a command no longer fixes the budget forever: a Settings change takes effect immediately without restart/re-registration (the comment in `set_plugin_settings` already says "commands read the settings when they run").

### 2.2. Hard limits and validation

- Constants next to `DEFAULT_FUEL`: `MIN_FUEL_M = 500`, `DEFAULT_FUEL_M = 500`, `MAX_FUEL_M = 2000` (or another agreed ceiling, but it must be finite; 2 billion fuel ≈ 4× the current budget).
- Allowed type for the `fuel_budget` field: an integer in millions of fuel. Below the minimum → the minimum or rejection with a clear reason; above the ceiling → **clamp to the ceiling** and a warning in the log (or rejection of the Settings save — choose and fix it in the error text); non-number/negative/fractional → rejection from `set_plugin_settings` with an English message that does not break the window.
- `commands` stays `DEFAULT_COMMANDS` (5000) and is not raised by the setting; `MAX_BATCH` (30 min) is unchanged.
- `describe` keeps using `Limits::DESCRIBE` (50 M, 0 commands) and does not read user settings.

### 2.3. Fuel exhaustion diagnostics (mandatory part)

Currently, when it stops, the user sees only `all fuel consumed ... ({profile} profile: {budget} M fuel); it stopped at ...` (`crates/plugin/src/runtime.rs`, lines ~668–674): this is the **allocated** budget, not the fuel spent. Meanwhile `left = guard.store.get_fuel()` (~line 643), `budget.fuel`, `calls` and `trail()` (lines ~372–380, which already log "used X of Y M fuel; last steps, and the fuel left when each ran") are available.

Required:

1. **In the error text** returned to the caller and shown in the plugin report, include the actual numbers:
   `all fuel consumed: used <used> of <budget> M fuel (<pct>%) in <calls> command(s), <profile> profile; it stopped at \`<last>\``,
   where `used = budget.fuel - left`, `pct = used / budget.fuel * 100`. The profile and the last command are preserved.
2. **In `trail()`** add a final line with the fuel spent and the cost of the last recorded step/command (the difference in `fuel` before and after, i.e. `left` minus the remainder at the last `remember`), so it becomes visible exactly where the fuel was burned.
3. **In `host_info()`** add the keys `fuel_used` (M or raw u64 — fix and document), `fuel_left` and `limits.fuel`/`limits.profile` (the latter already exist), so the script can print consumption itself and warn in advance about a shortfall before it stops.
4. **Estimating the required budget** form the progress the script already reports via `@progress <done>/<total> [<stage>]`: remember the last valid `<done>/<total>` in `HostState` and, when stopping on fuel, add to the message the estimate
   `estimated fuel to finish ≈ ceil(used × total / done) M` (only if `done > 0` and `total >= done`), with an explicit note "approximate, based on reported progress"; when there is no progress, write that the estimate is unavailable and show the cost of the last step. With `@next` batches, progress accumulates across batches and the estimate applies to the whole run.
5. The failure log (`record_call_failure`, ABI 5) must store the same numbers (used/budget/estimate) so they can be read after the window is closed.

`describe` and `MAX_BATCH` are not affected; the estimate does not guarantee success when steps vary widely, but it gives the user a concrete value for the `fuel_budget` field in Settings.

## 3. Acceptance criteria

1. A plugin without the `fuel_budget` field gets exactly the previous `Limits::DEFAULT` (500 M / 5000, `default`); ABI 1–5 are untouched.
2. A plugin with `fuel_budget: 1500` in Settings invokes the script with 1.5 billion fuel; `host_info().limits.fuel == 1500000000`, and the profile in errors is `settings`.
3. `fuel_budget: 999999` cannot raise the limit above the ceiling; `fuel_budget: "abc"` / `-1` is rejected with a clear text; the Settings window does not break.
4. Changing `fuel_budget` takes effect without restarting BIMCraft; `describe` stays at 50 M / 0 commands; `MAX_BATCH` is unchanged.
5. With an artificially low budget, the error contains `used X of Y M fuel (pct%) in N command(s)`, the last command, the estimate `estimated fuel to finish ≈ … M` (when `@progress done/total` is available), and `host_info()` returns `fuel_used`/`fuel_left`; the same information reaches `trail()` and the ABI 5 failure log.
5. `cargo check` and `cargo clippy` (without `--all-targets`) pass; tests are not run without a direct request from the user.