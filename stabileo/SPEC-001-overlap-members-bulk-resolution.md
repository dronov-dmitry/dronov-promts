# SPEC-001 — Bulk removal / keeping of members on overlaps

| Field | Value |
|-------|-------|
| Date | 2027-01-01 |
| Status | Open |
| Project | Stabileo (`stabileo/`) |
| Component | Editor question card (`ConnectionPrompt`), overlap question queue |
| Importance | Medium — obstructs work with `.ded` files containing many overlapping members |

---

## 1. Problem statement

When opening a `.ded` file (as well as on DXF/CAD import and after some edits), the editor shows a card asking about an overlap of members:

> `13 / 13`
> `Member 160 overlaps member 142 over 0.625 m.`
> `[Remove member 160]` `[Keep both]`
> `‹ ›`

Questions are queued: each overlapping member requires pressing its own button — "Remove member N" or "Keep both". With 13 or more overlaps this takes 13 separate clicks (plus arrow navigation), which is inconvenient and error-prone.

**Required:**

1. Allow a single action to apply a decision to all remaining overlap questions at once — "remove all" or "keep all".
2. Add a zoom button to the same dialog: clicking it zooms the viewport to the pair of overlapping members; the dialog stays open, and then "Remove member N" can be pressed to watch the member disappear right in the zoomed view.

---

## 2. Current behavior (how it works now)

Call chain:

1. File opening — `web/src/lib/store/file.ts`:
   - `loadProject()` (around line 720) and `loadFile()` (around line 768), after loading the model, call `askAboutOverlapsInModel()`;
   - the same is done on DXF/CAD import: `web/src/components/DxfImportDialog.svelte:143`, `web/src/components/CadImportWizard.svelte:743`.
2. Question creation — `web/src/lib/model/edit/connection-questions.ts`:
   - `overlapPairs()` finds pairs of overlapping members via `overlappingMemberPairs()` from `web/src/lib/engine/model-diagnostics.ts`;
   - `askAboutOverlapsInModel()` calls `askAboutPair(p, { ownStep: true })` for each pair;
   - `askAboutPair()` puts a question into the queue `connectionPrompt.ask({...})` with key `overlap:${p.a}-${p.b}`;
   - accept button = `t('overlap.removeOne')` → `modelStore.removeElement(p.b)`;
   - decline button = `t('overlap.keepBoth')` → `declined: () => keepBoth(p.a, p.b)` (writes `Element.keptOver`, no undo step) and, for a freshly drawn member, `afterKeep()` — a connection question;
   - `stillApplies: () => stillOverlap(p.a, p.b)` — the question disappears on its own once the pair is no longer relevant.
3. Queue — `web/src/lib/store/connection-prompt.svelte.ts`:
   - `ConnectionQuestion` contains `message`, `accept`, `decline`, `run`, `stillApplies`, `key`, `undoesEdit`, `ownStep`, `declined`;
   - `connectionPrompt.ask / accept / decline / next / previous / clear`;
   - `current`, `count`, `index` — what the card displays (`13 / 13`);
   - on `ownStep` (file open/import) accept runs `modelStore.batch(q.run)` — a separate undo step, so Ctrl+Z restores the file as opened rather than the state before opening.
4. UI — `web/src/components/ConnectionPrompt.svelte`:
   - card `data-testid="connection-prompt"`;
   - when `count > 1`, shows navigation `‹ {at+1} / {count} ›` (`connection-nav`, `connection-prev`, `connection-next`, `connection-pos`);
   - two buttons: `connection-accept` and `connection-decline`.
5. Localization — keys `overlap.duplicate`, `overlap.overlaps`, `overlap.removeOne`, `overlap.keepBoth` in `web/src/lib/i18n/locales/*.ts` (ru, en, de, es, fr, id, it, ja, ko, pl, pt, tr, vi and complete dictionaries in `locales/complete/`).
6. Tests — `web/src/lib/model/edit/__tests__/connection-overlap-steps.test.ts` (including undo checks on file open and remembering "Keep both" via `keptOver`).

**Important:** a single queue may contain not only overlap questions (`key: overlap:*`) but also connection questions (`key: member:*`, `key: node:*` — "Connect", "Merge nodes", "Split and connect"). Bulk actions must affect **only** overlap questions.

---

## 3. Goal

In the question card, when the queue contains more than one overlap question, show two additional buttons:

- **"Remove all ({n})"** — remove all members proposed for removal in all remaining overlap questions;
- **"Keep all ({n})"** — keep all pairs from the remaining overlap questions (remember as `keptOver`).

where `{n}` is the number of live (still applicable) overlap questions in the queue at display time.

After pressing one of the buttons, all corresponding overlap questions are removed from the queue in a single action.

---

## 4. UI requirements

### 4.1. Bulk action buttons

1. Buttons are shown in `ConnectionPrompt.svelte` only when there is **more than one** live overlap question in the queue (`overlapCount >= 2`). With a single question the UI is unchanged.
2. Button text — new localization keys:
   - `overlap.removeAll`: "Remove all ({n})";
   - `overlap.keepAll`: "Keep all ({n})".
3. The `{n}` counter accounts only for live overlap questions (that passed `stillApplies`), not connection questions and not already removed questions.
4. If the queue contains both overlaps and connection questions:
   - bulk buttons affect only overlaps;
   - after a bulk action connection questions remain in the queue and are shown as usual;
   - if no overlap questions remain, the bulk buttons disappear.
5. Existing navigation `‹ at / count ›`, single "Remove member N" / "Keep both" buttons and their behavior are preserved.
6. Buttons must fit in the card on narrow screens (media query `max-width: 600px`), must not overlap the message and must not break the current layout.
7. Enter still confirms **only the current** single question. Bulk actions must not be bound to Enter/Esc, so that all members cannot be accidentally removed.
8. Bulk buttons must have clear `data-testid`s (e.g. `connection-remove-all`, `connection-keep-all`) for e2e/component tests.

### 4.2. Zoom button to the overlap location ("Show")

1. In the overlap question card add a button **"Show"** (`overlap.focus`, tooltip/`aria-label` — "Show overlapping members on the scheme"; `data-testid="connection-focus"`). The button is shown both for a single question and for several (it refers to the **current** question, not the whole queue).
2. Clicking the button:
   - selects both members of the pair (`p.a` and `p.b`) and zooms the viewport to their nodes — analogous to the existing "Show selection" action (Alt+Z), which listens for the `stabileo-zoom-to-selection` event in `Viewport.svelte` (around line 576) and `Viewport3D.svelte` (around line 1251);
   - works in both 2D and 3D viewports (both already handle this event);
   - **does not close or advance** the card: the question, the `at / count` counter and the queue stay as they were, so that immediately after zooming one can press "Remove member N" or "Keep both"/a bulk button;
   - is a view-only action: creates no undo step, does not change `modelStore.modelVersion` (calculation is not reset) and does not change the model;
   - does not trigger zoom automatically when showing the next question or navigating `‹ ›` — only on explicit click (the camera must not "jump" by itself).
3. After zooming the user presses "Remove member N" (or "Remove all") and sees the removal in the current zoomed view: the viewport does not return to the overall view, the removed member disappears from the screen, the camera stays in place; the card moves to the next question or closes.
4. If the pair's members are already absent or the question is stale (`stillApplies === false`), clicking does nothing (or the button is inactive) — without errors.
5. The button must be keyboard-accessible as an ordinary button, but **must not** have an Enter/Esc shortcut (Enter is reserved for confirming the current question).
6. For an overlap question in `ConnectionQuestion` pass focus data (e.g. `focus?: { elements?: number[] }` or `focusElements: [p.a, p.b]`), so that the card does not parse `message` and does not depend on question text.

### 4.3. Semantics of "Remove all"

1. Take a snapshot of all live overlap questions in the queue (by question type marker, not by parsing the `message` string).
2. For each applicable question execute its `run()` — `modelStore.removeElement(p.b)`.
   - If the same member `p.b` appears in several pairs, remove it once, without errors; remove all related questions.
3. All removals are performed as **one undo step**:
   - for questions raised on file open/import (`ownStep: true`) — a separate step (`modelStore.batch`), so that one Ctrl+Z restores all removed members (file as opened), and the next Ctrl+Z restores the state before opening;
   - for questions after an edit, if the model and undo stack have not changed since the question (`untouched`), merging with the last step is allowed, analogous to a single `accept()`;
   - otherwise — one new undo step.
4. Remove from the queue all overlap questions that were processed (and those whose `stillApplies` became false after removals). Do not touch connection questions.
5. Questions already answered (by single clicks) are not affected: the bulk action applies only to the remaining ones.
6. After the action the queue index/counter is recalculated; if no questions remain, the card disappears.

### 4.4. Semantics of "Keep all"

1. For each live overlap question call its `declined` handler (or equivalent):
   - `keepBoth(a, b)` adds `a` to `Element.keptOver` of the newer member `b` (no duplicates in the array);
   - for overlaps of a freshly drawn member, `afterKeep()` is executed — the connection question that the overlap postponed must be asked (the member must not be left "hanging" without a connection).
2. This is **not a model edit**:
   - no undo step is created (`historyStore.undoCount` does not change);
   - `modelStore.modelVersion` does not change (calculation is not reset);
   - `keptOver` is saved in `.ded` and in the compact share link (as it is now for a single "Keep both"), so on reopening the file these pairs are no longer asked about.
3. All processed overlap questions are removed from the queue; connection questions, including those added by `afterKeep()`, remain.

### 4.5. Robustness

- If by the time of the click some questions are stale (member removed, undo, pair no longer overlaps) — they are skipped without exceptions and without removing anything extra.
- Pressing again with an empty overlap list does nothing.
- The action must not break the existing logic of `connectionPrompt.accept()/decline()` and `keptOver`.
- The "Show" button must not crash if a node/member of the pair is already absent from the model.

---

## 5. Recommended implementation

| File | Changes |
|------|---------|
| `web/src/lib/store/connection-prompt.svelte.ts` | Add a question category marker (e.g. `kind?: 'connect' \| 'overlap'` or `group?: 'overlap'`) and focus data (`focus?: { elements?: number[] }`) to `ConnectionQuestion`; methods `overlapCount()`, `acceptAllOverlaps()`, `declineAllOverlaps()` (or generalized `resolveAll(kind, accept)`), working correctly with `live()`, `prune()`, `index` and `ownStep`/`untouched` |
| `web/src/lib/model/edit/connection-questions.ts` | In `askAboutPair()` mark the question as an overlap (do not rely on the `key` prefix) and pass `focus: { elements: [p.a, p.b] }`; extract common remove/keep actions if needed |
| `web/src/components/ConnectionPrompt.svelte` | "Show" button (`connection-focus`): select members from `q.focus.elements` (`uiStore.selectElements(...)` / `setSelection`) and dispatch `window.dispatchEvent(new CustomEvent('stabileo-zoom-to-selection'))`, without touching the queue; show "Remove all ({n})" / "Keep all ({n})" buttons when `overlapCount >= 2`, handlers for the new methods, styles and `data-testid`s |
| `web/src/lib/i18n/locales/*.ts` (ru, en, de, es, fr, id, it, ja, ko, pl, pt, tr, vi and `complete/`) | New keys `overlap.removeAll`, `overlap.keepAll`, `overlap.focus` (and its tooltip); pass locale parity checks |
| `web/src/lib/model/edit/__tests__/connection-overlap-steps.test.ts` (and a store/component test if needed) | Tests for bulk actions (see section 6) |

Architecture requirements:

- Question type must not be determined by parsing `message` or arbitrary strings — only by an explicit marker in `ConnectionQuestion`.
- Bulk operations are methods of the `connectionPrompt` store, not logic in the `.svelte` component.
- Backward compatibility: existing `ask()` calls without the new field continue to work as connection questions.

---

## 6. Acceptance scenarios (tests)

1. **Opening a `.ded` with 13 overlaps.** Card shows `13 / 13`, buttons "Show", "Remove all (13)" and "Keep all (13)".
2. **"Remove all" on an opened file.** All 13 duplicate members removed in one action, card disappears; one Ctrl+Z restores all 13 members (file as opened), second Ctrl+Z restores state before opening.
3. **"Keep all" on an opened file.** All 13 pairs marked `keptOver`; `historyStore.undoCount` and `modelStore.modelVersion` unchanged; card disappears; after saving and reopening the file 0 questions; compact share link preserves `keptOver` (`compactLoses(...) === false`).
4. **Zoom to overlap.** Pressing "Show" in the card zooms the viewport to the two overlapping members (2D and 3D), the card stays on the same question with the same counter; no undo step is added, `modelStore.modelVersion` does not change.
5. **Zoom then removal.** Press "Show", then "Remove member N": the member disappears in the zoomed view, the camera does not return to the overall view, the card moves to the next question or closes.
6. **Zoom then bulk action.** Press "Show", then "Remove all (13)": the viewport stays in the pair's area (or current view), removed members disappear, the queue closes.
7. **Zoom with a single question.** The "Show" button is present even with one question; bulk buttons are not shown in that case.
8. **Stale pair.** If a member of the pair is removed/undone before pressing "Show", the click does nothing and raises no errors.
9. **Mixed queue.** An overlap question + a connection question (e.g. member drawn over another and kept): the bulk button counts only overlaps and does not remove/confirm the connection question; after the bulk action the connection question remains.
10. **Single overlap question.** Bulk buttons are not shown, behavior unchanged.
11. **Partial resolution.** Remove 2 questions with single clicks, then "Remove all (11)" — the remaining 11 are removed, counter behaves correctly.
12. **One member in several pairs.** Bulk removal does not crash and removes the member once, removing all related questions.
13. **Stale question.** If before a bulk action a member is already removed/undone, the action skips the stale question without errors.
14. **"Keep all" after drawing.** For a member drawn over another, after "Keep all" the postponed connection question appears, as with a single "Keep both".
15. **Mobile width.** Card with "Show" button, four action buttons and navigation does not break layout at width ≤ 600px.
16. **Keyboard.** Enter confirms only the current single question; no bulk removal happens on Enter/Esc; the "Show" button is keyboard-accessible as an ordinary button without conflicting with Enter/Esc.

---

## 7. Out of scope

- Changes to the overlap detection algorithm (`overlappingMemberPairs`, `overlappingCollinearWarnings`) and diagnostic texts.
- A global setting "always remove/keep overlaps" outside the file (remembering the choice is already provided by `keptOver` in the model).
- Bulk actions and the "Show" button for connection questions (`connect.*`) — they remain per-item; the `focus` mechanism in `ConnectionQuestion` can be extended to them later.

---

## 8. References to key code locations

- `web/src/lib/model/edit/connection-questions.ts` — `askAboutPair`, `askAboutOverlapsInModel`, `askAboutOverlaps`, `keepBoth`, `overlapPairs`.
- `web/src/lib/store/connection-prompt.svelte.ts` — `connectionPrompt` queue, `ConnectionQuestion`, `accept`, `decline`, `clear`.
- `web/src/components/ConnectionPrompt.svelte` — card and buttons.
- `web/src/lib/store/file.ts` — `loadProject` (~720), `loadFile` (~768).
- `web/src/components/DxfImportDialog.svelte:143`, `web/src/components/CadImportWizard.svelte:743` — import.
- `web/src/lib/engine/model-diagnostics.ts` — `overlappingMemberPairs` (~633).
- `web/src/lib/i18n/locales/ru.ts:14522–14525` — current `overlap.*` strings.
- `web/src/lib/model/edit/__tests__/connection-overlap-steps.test.ts` — existing overlap and undo tests.
- `web/src/components/Viewport.svelte` (~576) and `web/src/components/Viewport3D.svelte` (~1251) — handlers for `stabileo-zoom-to-selection` (zoom to selection, Alt+Z); `web/src/lib/store/ui.svelte.ts` — `zoomToFit` (~1722), `selectElements` / `setSelection`; `web/src/components/KeyboardShortcuts.svelte` (~142) — example of invoking zoom to selection.
