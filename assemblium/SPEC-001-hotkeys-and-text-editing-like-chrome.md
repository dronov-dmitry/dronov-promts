# SPEC-001. Hotkeys and Text Editing Like Chrome

**Project:** Assemblium (pure x86-64 NASM web browser)  
**Source version:** `v0.10.1`, commit `67c98aa`  
**Working folder:** `/media/kat/Seagate5-2/00_Opensource/45_assemblium`  
**Source folder:** `/media/kat/Seagate5-2/00_Opensource/45_assemblium/assemblium`  
**Date:** 2026-12-30  
**Status:** draft for implementation

---

## 1. Goal

Add full Chrome-like text handling to the GUI browser Assemblium for input fields:

- `Ctrl+A` — select all content of the field;
- `Ctrl+C` — copy the selected text to the system clipboard;
- `Ctrl+X` — cut the selected text;
- `Ctrl+V` — paste text from the system clipboard;
- cursor movement, text selection with keyboard and mouse, deletion of the selection, undo/redo of input and related standard shortcuts.

The main scenario from the user's request is the **browser address/search bar**, where currently only character-by-character input, `Backspace` and `Enter` work, while `Ctrl+A/C/V` do not.

---

## 2. Current State (facts from the code)

| Area | File / location | Current behavior |
|---|---|---|
| Key handling | `src/main.asm`, `.on_keypress` | Global `Ctrl+Q/T/W/L/F` and `Ctrl+Shift+C` are handled first, then Find Bar, DevTools, URL bar, form fields and JS |
| Address bar | `src/main.asm`, `.chk_url_focus` | Only `Escape`, `Enter`, `Backspace` and printable ASCII `32..126` are supported. No arrows, `Delete`, selection or clipboard |
| `Ctrl+L` | `src/main.asm`, `.focus_url_clear` | Focuses the URL bar, but the string is **cleared** instead of selecting all text |
| `Ctrl+C` | `src/main.asm` | Outside `Ctrl+Shift+C` (DOM picker) it is not handled |
| HTML form fields | `src/main.asm`, `.chk_input_focus` | Only character-by-character input and `Backspace`; value in `NODE_INPUT_BUF` limited to 250 bytes |
| Find Bar | `src/main.asm`, `.chk_find_keys` | Only input, `Backspace`, `Enter`, `Escape`; 128-byte buffer |
| DevTools Console / CSS editor | `src/render/devtools.asm` | Own key parsing, no shared selection or clipboard |
| Rendering | `src/render/layout.asm` | Address bar and Find Bar are drawn as plain text; no selection highlight or caret |
| X11 keyboard | `src/render/x11.asm`, `.ev_keypress` | Modifiers normalized into `MOD_SHIFT/MOD_CTRL/MOD_ALT`; special keys mapped to `UIKEY_*`; `SelectionRequest/SelectionNotify` events are not handled |
| Wayland keyboard | `src/render/wayland.asm`, `.chk_keyboard` | `modifiers` and `key` supported; `wl_data_device`/`data_offer`/`wl_data_source` missing |
| Clipboard | `src/` (whole project) | No system clipboard implementation |
| UI state | `include/abi.inc` | `BS_URL_FOCUSED`, `BS_URL_LEN`, `BS_URL_BUF`, `BS_FIND_OPEN`, `BS_FIND_LEN`, `BS_FIND_BUF`, `BS_CONSOLE_FOCUSED`, `BS_STYLE_EDIT_FOCUSED`; no cursor/selection fields |

---

## 3. Scope

### In scope (P0)

1. Unified single-line editable text field model: text, cursor position, selection anchor, selected range.
2. Address bar (`BS_URL_*`): full set of editing and clipboard keys.
3. Find Bar (`BS_FIND_BUF`): same behavior; after query change recompute matches as with normal input.
4. HTML `<input>` fields (`NODE_INPUT_BUF`): editing, selection, paste/copy/cut, layout update after change.
5. Linux system clipboard:
   - X11: `CLIPBOARD` protocol (SelectionRequest/SelectionNotify/SelectionClear, TARGETS, `UTF8_STRING`/`STRING`).
   - Wayland: `wl_data_device_manager` / `wl_data_device` / `data_offer` / `wl_data_source` for selection.
   - In-process fallback buffer when the system clipboard is unavailable or the owner does not respond.
6. Rendering: caret in the active field, highlight of selected text, horizontal scrolling of the field for long text.
7. Mouse in text fields: set cursor by click, drag selection, double click — word, triple click — whole field. Mandatory for the Find Bar search string (`BS_FIND_BUF`) too: click sets the cursor at the click position, drag selects a range, double/triple click selects word/whole query; after selection `Ctrl+C`, `Ctrl+X`, `Ctrl+V`, `Backspace`/`Delete` work.

### In scope (P1, desirable in the same iteration)

1. `Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z` — undo and redo of editing (per-field history, at least 32 steps).
2. `Ctrl+Left/Right`, `Ctrl+Backspace/Delete` — word movement and deletion.
3. `Shift+Insert`, `Ctrl+Insert` — paste and copy (alternative shortcuts).
4. X11 `PRIMARY` selection (mouse selection + middle-button paste) and middle button in fields.
5. DevTools Console and CSS editor via the same text field model.
6. Unicode/UTF-8 support in clipboard and input fields (minimum: correct insertion of UTF-8 without splitting multibyte characters; per-code-point movement).

### Out of scope

- Clipboard for Windows/macOS (keep architecture portable, but acceptance on Linux X11/Wayland).
- Editing page content (contenteditable), selecting text on pages and copying from pages.
- Tabs, history, page search beyond the listed fields.
- Replacing/rewriting the HTML, CSS or JS parser.

---

## 4. Terms

- **Field** — single-line text editor (address bar, Find Bar, `<input>`, Console).
- **Cursor (caret)** — insertion position between bytes/characters, `0..len`.
- **Anchor** — the other end of the selection; selection exists when `anchor != caret`.
- **Selection** — range `[min(anchor, caret), max(anchor, caret))`.
- **Clipboard** — system (`CLIPBOARD` X11 / Wayland selection) with local fallback.

---

## 5. Functional Requirements

### 5.1. Text Field Model

For each editable field store:

- text buffer (existing `BS_URL_BUF`, `BS_FIND_BUF`, `BS_CONSOLE_IN`, `NODE_INPUT_BUF`, CSS editor buffer);
- length `len`;
- cursor position `cursor` (`0..len`);
- selection anchor `anchor` (`0..len`);
- focus flag;
- for history (P1): array of text/cursor snapshots.

Rules:

1. Indices are byte-based, but with UTF-8 (P1) movement and deletion happen on code point boundaries.
2. After any text mutation guarantee NUL-termination and respect the field limit:
   - URL: `URL_MAX_LEN` (currently 1024 bytes, `BUFS_URL` 1672..2695);
   - Find: 128 bytes (`BS_FIND_BUF`, max 126 characters in current logic);
   - HTML `<input>`: 250 bytes (`NODE_INPUT_BUF`);
   - Console: 256 bytes (`BS_CONSOLE_IN`).
3. On paste that does not fit, insert as much as fits (up to a code point boundary), never overflow the buffer.
4. All single-line fields do not accept `\n`, `\r`, `\t`: on insert/input they are replaced with a space or dropped; line breaks from the clipboard are normalized to spaces.
5. Control characters `< 0x20` and `0x7F` are not inserted.

### 5.2. Keyboard Requirements (Chrome-like behavior)

Priority: if a text field has focus, it handles keys **before** global hotkeys and page navigation. Exceptions: `F12`, `Ctrl+Q`, `Ctrl+T`, `Ctrl+W`, `Ctrl+F`, `Alt+Left/Right` may remain global if they do not conflict with editing.

| Shortcut / key | Action in field |
|---|---|
| `Ctrl+A` | Select all content: `anchor=0`, `cursor=len` |
| `Ctrl+C` | Copy selection to system clipboard (internal fallback), without changing text or selection |
| `Ctrl+C` without selection | Copy nothing; do not overwrite the clipboard |
| `Ctrl+X` | Copy selection to clipboard and delete it; cursor to start of deleted range; no selection — no change |
| `Ctrl+V` | Insert clipboard text at cursor instead of selection; if clipboard has no text (or empty) — no change |
| `Ctrl+Z` (P1) | Undo last text/selection change |
| `Ctrl+Y`, `Ctrl+Shift+Z` (P1) | Redo the undone change |
| `Backspace` | If selection exists — delete it; otherwise delete character left of cursor |
| `Delete` | If selection exists — delete it; otherwise delete character right of cursor |
| `Ctrl+Backspace` (P1) | Delete word to the left |
| `Ctrl+Delete` (P1) | Delete word to the right |
| `Left` / `Right` | Move cursor by one character; with `Shift` — change selection size (anchor stays) |
| `Ctrl+Left` / `Ctrl+Right` (P1) | Move by word (with `Shift` — select by words) |
| `Home` / `End` | Cursor to start/end (with `Shift` — select to start/end) |
| `Ctrl+Home` / `Ctrl+End` | For a single-line field equivalent to `Home`/`End` |
| `Shift+Insert` (P1) | Same as `Ctrl+V` |
| `Ctrl+Insert` (P1) | Same as `Ctrl+C` |
| `Escape` | Remove focus from the field; for URL bar — restore the displayed URL of the current page (do not break existing behavior) |
| `Enter` | Address bar — navigate to URL; Find Bar — next match; `<input>` — submit form |
| Ordinary printable character | Insert character at cursor instead of selection, move cursor |

Modifier requirements:

1. Shortcuts work with Caps Lock on and with Shift (e.g. `Ctrl+Shift+V` = `Ctrl+V` in Chrome; at least support `Ctrl+Shift+C/V` where it does not conflict with DOM picker).
2. `Ctrl+Shift+C` in the address bar: copy takes priority when the field is focused; DOM picker (`BS_PICKER_ACTIVE`) works only when the field is not focused.
3. Letter global hotkeys (`q`, `t`, `w`, `l`, `f`) must not be typed into the field: they arrive with `MOD_CTRL` and are handled as commands, not text.
4. If a fragment is selected and the user starts typing or pasting — the selection is replaced by the typed text.

### 5.3. `Ctrl+L` and Focus Behavior

1. `Ctrl+L` moves focus to the address bar.
2. Unlike the current `.focus_url_clear` (which clears the string), Chrome behavior: **select the whole current URL** (`anchor=0`, `cursor=len`), so immediate typing replaces the address and `Ctrl+C` copies it. Clearing may be kept only for an explicit separate action, but not for `Ctrl+L`.
3. Click on the address bar places the cursor at the click position (not always at the end); a repeated click/`Ctrl+A` selects everything.
4. `Escape` in the address bar removes focus and restores the actual page URL.
5. The address/search bar supports mouse selection like other fields: click sets the cursor at the click position, drag selects a range, double click selects a word, triple click selects the whole URL/query; selection is highlighted and `Ctrl+C/X/V` work.
6. Pressing `Enter` in the address/search bar (including right after typing, pasting or mouse selection) starts navigation to the entered URL/search query: the string is normalized (`normalize_input_url`) and the corresponding page opens (tab/history updated and repainted). `Enter` must not be lost because the field was selected by mouse and must not insert a newline.

### 5.4. Linux Clipboard

#### 5.4.1. Common Interface (internal API)

Introduce a module (e.g. `src/sys/clipboard.asm` or `src/ui/clipboard.asm`) with at least:

- `clipboard_init(state)` — initialization at GUI startup;
- `clipboard_set_text(ptr, len)` — put UTF-8/ASCII text into the system clipboard and local fallback;
- `clipboard_get_text(out_buf, max_len) -> len` — get text from the system clipboard or fallback;
- `clipboard_poll_event(event)` — clipboard event handling, embedded in the common event loop (`gui_poll_event` / main loop);
- `clipboard_has_text() -> 1/0`.

Requirements:

1. Local fallback buffer is mandatory: `Ctrl+C` inside Assemblium followed by `Ctrl+V` must work even without a response from an external clipboard owner.
2. Text stored as UTF-8; in X11 request/provide `UTF8_STRING` (fallback to `STRING` for ASCII if needed).
3. Fetching from an external app must not block the UI for more than 200 ms; on timeout/refusal use fallback or insert nothing.
4. Inserted text size is limited by the field limit; the clipboard must not overflow the stack/heap.
5. Do not insert data from non-text formats (`UTF8_STRING`, `text/plain;charset=utf-8`, `text/plain`, `STRING`).

#### 5.4.2. X11

1. Check whether a ready X11 event mechanism already exists in `src/render/x11.asm`; claim `CLIPBOARD` ownership via `SetSelectionOwner` on the browser window.
2. Handle events:
   - `SelectionRequest` — provide `TARGETS` and the requested text (`UTF8_STRING`/`STRING`), send `SelectionNotify` to the requesting window; for unsupported target set `property = None`;
   - `SelectionNotify` — accept the reply for `clipboard_get_text` (read property, delete property after reading);
   - `SelectionClear` — reset the ownership flag.
3. On `Ctrl+C`/`Ctrl+X` after `SetSelectionOwner` store the text and serve it on request until ownership is lost.
4. P1: support `PRIMARY` for mouse selection and middle-button paste.
5. Account for X11 asynchrony: `Ctrl+V` may complete after `SelectionNotify` is received, after which the field must be updated and repainted.

#### 5.4.3. Wayland

1. Connect to `wl_data_device_manager` (global object from registry), create `wl_data_device` with seat.
2. For copy: create `wl_data_source`, offer MIME `text/plain;charset=utf-8`, `text/plain`, `UTF8_STRING` (as needed), call `set_selection`; handle `send` and `cancelled`.
3. For paste: handle `wl_data_device.selection` / `data_offer`, pick a text MIME, call `receive` into a pipe/temp file, read the result asynchronously and update the active field.
4. Do not block the Wayland event loop waiting for data.

### 5.5. Display and UX

1. In the active field draw the caret at position `cursor`.
2. When selection is non-empty draw a rectangular highlight of the selected text (contrasting background/text color, without breaking the current Chrome-like theme palette).
3. When the whole URL is selected the text is visually highlighted (as in Chrome).
4. A long URL/query must not overflow the field: provide horizontal scrolling/clipping keeping the cursor visible.
5. After any field change set `BS_NEEDS_REPAINT = 1`; for `<input>` additionally call `layout_build` as currently.
6. Caret and selection must not overlap chrome buttons (back/forward/tabs/F12) and DevTools.
7. The Find Bar search string participates in mouse selection on equal terms with the address bar and `<input>`: click on the query sets the caret at the click position, drag selects the given range, double click selects a word, triple click selects the whole query; selection is highlighted and `Ctrl+C/X/V` and `Backspace/Delete` apply to it. Match recomputation and `Enter` navigation continue to work.

### 5.6. Event Routing

1. In `.on_keypress` (`src/main.asm`) determine the active text field by priority:
   - Find Bar open → Find Bar;
   - DevTools Console/CSS focused → corresponding editor;
   - `BS_URL_FOCUSED` → address bar;
   - `BS_FOCUSED_NODE >= 0` → `<input>` field;
   - otherwise — global hotkeys/navigation/JS.
2. While a field is focused, printable characters and editing keys must not go to `js_dispatch_key`, `pdf_view_handle_key` or page scrolling.
3. Global shortcuts that change browser state (`Ctrl+T`, `Ctrl+W`, `Ctrl+F`, `Ctrl+L`, `F12`) are kept, but their conflict with the new editing shortcuts is avoided.
4. Mouse events (`EV_MOUSE_DOWN`, `EV_MOUSE_MOVE`) within a field bounds are routed to its cursor/selection logic, not to page/link clicks.

---

## 6. Non-functional Requirements

1. **Technology:** only NASM x86-64, no libc, no external libraries and no C/Rust; static ELF is preserved (`ldd ./assemblium` → `not a dynamic executable`).
2. **Size:** final `assemblium` stays `< 1 MB` (currently 918,408 bytes); desired implementation growth — no more than 32 KB.
3. **Build dependencies:** no new tools/packages; build via existing `Makefile` (`make`, `nasm`, `ld`, `strip`).
4. **Cross-platform build:** do not break `make windows` and `make macos` targets (for non-Linux, clipboard function stubs are acceptable if the platform implementation is not part of this task).
5. **Sandbox:** do not weaken `seccomp-bpf`/Landlock; if new syscalls are needed (e.g. `pipe2`, `recvmsg`/`sendmsg` over existing sockets), add them to the allowlist deliberately and verify headless/sandbox modes still work.
6. **Performance:** key handling and field repaint must not cause noticeable delays; typing a character on an open page must not reload the page or rebuild the whole DOM unnecessarily.
7. **Reliability:** empty buffer, missing `CLIPBOARD` owner, closing the owning app, oversized text, binary data, simultaneous ownership by another app — must not cause crash, hang or memory corruption.
8. **Code:** comments and messages in English; follow the style of existing NASM modules.

---

## 7. Architectural Guidance for Implementation

1. **Field state.** Extend `include/abi.inc` with editing state fields (approximate composition, names to be aligned with existing style):
   - for URL: `BS_URL_CURSOR`, `BS_URL_ANCHOR`;
   - for Find: `BS_FIND_CURSOR`, `BS_FIND_ANCHOR`;
   - for Console/CSS: analogous fields;
   - shared/temporary selection and paste buffers.
2. **Common editing module.** Extract into a separate NASM module (e.g. `src/ui/textedit.asm`) operations over `(buf, len, cursor, anchor, capacity)`:
   - clip/length, normalize/delete selection, insert/overwrite selection, move cursor, select all, word boundaries, copy/cut/paste wrappers.
   - Wire the module into `SRCS_COMMON` or `SRCS_LINUX` in `Makefile` (taking into account common calls from `main.asm`).
3. **Rendering.** In `src/render/layout.asm` add caret/selection rendering for URL bar, Find Bar and `<input>`; for long text — compute the visible window from cursor position.
4. **Keyboard input.** In `src/main.asm` replace scattered parsing in `.chk_url_focus`, `.chk_find_keys`, `.chk_input_focus` with calls to the common module; in X11/Wayland add clipboard events and missing keys (`UIKEY_*` as needed).
5. **Mouse.** In `src/main.asm` click/move handlers determine hit inside the field rectangle (coordinates already used by layout/chrome hit-testing) and pass the position to caret/selection logic.
6. **Clipboard events.** Ensure `clipboard_poll_event` is called from the main GUI event loop (where X11/Wayland are polled), so `SelectionNotify`/Wayland events are handled without UI hang.

---

## 8. Verification Plan and Acceptance Criteria

### 8.1. Build

```bash
cd /media/kat/Seagate5-2/00_Opensource/45_assemblium
./scripts/debug.sh      # assemblium-debug with DWARF for debugging
./scripts/release.sh    # stripped assemblium + archive + SHA256SUMS
```

Check:

- both builds exit with code 0;
- `./assemblium --version` prints `Assemblium 0.10.1 ...`;
- `ldd assemblium/assemblium` shows no dynamic libraries;
- size of `assemblium/assemblium` < 1,000,000 bytes.

### 8.2. Mandatory Manual Scenarios (GUI, X11; preferably also Wayland)

| # | Action | Expected result |
|---|---|---|
| 1 | `Ctrl+L`, then `Ctrl+A` | Whole URL selected; typing any character replaces the whole address |
| 2 | `Ctrl+C` in address bar with selected URL, then paste into terminal/another editor | Clipboard contains full URL |
| 3 | Copy text in another app, go to address bar, `Ctrl+V` | Text inserted at cursor; field repainted |
| 4 | Select part of URL, `Ctrl+X` | Fragment removed and placed in clipboard; cursor at deletion point |
| 5 | `Ctrl+V` with empty or non-text clipboard content | Nothing inserted, browser does not crash |
| 6 | Paste multiline text | Line breaks replaced with spaces/removed, field stays single-line |
| 7 | Paste text longer than field limit | Text truncated to limit without overflow or crash |
| 8 | `Ctrl+A`, `Backspace`/`Delete` | All content deleted, cursor at start/end per rules |
| 9 | `Left/Right`, `Home/End`, `Shift+arrows` | Cursor moves, `Shift` selects range |
| 10 | Click in middle of URL, type a character | Character inserted at click position, not at end |
| 11 | Drag mouse over URL, `Ctrl+C` | Selected fragment copied |
| 12 | Double click on a word, `Ctrl+C` | Word copied |
| 13 | `Ctrl+L` then `Escape` | Focus removed, actual page URL shown |
| 14 | `Ctrl+F`, type query, `Ctrl+A`, `Ctrl+C`, `Ctrl+V` | Find Bar works as text field, matches recomputed |
| 14a | `Ctrl+F`, type query, click in middle of query, drag mouse, `Ctrl+C`, then `Ctrl+X`/`Ctrl+V` | Cursor set by click, query selected by drag and highlighted, selected fragment copied/cut/pasted, matches recomputed |
| 14b | `Ctrl+F`, double click on a query word, then triple click on the field | Double click selects word, triple click selects whole query |
| 14c | Click/drag in address/search bar, type or paste URL, then `Enter` | Mouse selection works and highlighted; `Enter` opens the entered URL/search query, page loads and displays |
| 15 | `<input>` field on a test page: type, `Ctrl+A/C/V/X`, `Enter` | Field value changes, form submitted |
| 16 | `Ctrl+Shift+C` with focus in URL and outside field | In URL copies; outside toggles DOM picker as before |
| 17 | `Ctrl+Q/T/W/F/L`, `F12`, `Alt+Left/Right` | Global hotkeys keep working |
| 18 | `Ctrl+Z` / `Ctrl+Y` (P1) | Undo/redo of last text change |
| 19 | Close the clipboard-owning app and press `Ctrl+V` | No crash/hang; fallback used or nothing happens |
| 20 | Headless mode: `./assemblium --headless --markdown https://example.com/` | Output unchanged, no regressions |

### 8.3. Mandatory Regression Checks

- Opening a page via `Enter` in the address bar (including `normalize_input_url`).
- Back/Forward navigation, tabs, DevTools (Elements/Console/JIT), PDF viewer.
- `Ctrl+F` search and match navigation.
- Typing in `<input>` and form submission.
- Headless modes (`--headless`, `--markdown`, `--screenshot`, `--json`, `--mcp`, `--remote-debugging-port`).
- Builds `make windows` / `make macos` are not broken by new symbols/modules (if platform not implemented — stubs).

---

## 9. Definition of Done

1. P0 requirements from section 5 are implemented for address bar, Find Bar and `<input>`.
2. `Ctrl+A`, `Ctrl+C`, `Ctrl+V`, `Ctrl+X` work in GUI on X11 and Wayland, including exchange with external apps; internal fallback present.
3. Cursor and selection are rendered; mouse and keyboard control them predictably.
4. All scenarios from section 8 passed; `scripts/debug.sh` and `scripts/release.sh` builds successful.
5. Release binary size < 1 MB, static linking and absence of external dependencies preserved.
6. `README.md`/comments reflect the new hotkeys (short section), if accepted in the project.

---

## 10. Priorities and Risks

**Priorities:**

1. P0: field model + `Ctrl+A/C/V/X` + selection/caret rendering for URL bar.
2. P0: X11 `CLIPBOARD` + fallback; then Find Bar and `<input>`.
3. P0: Wayland selection.
4. P1: mouse (click/drag/double click), undo/redo, words, Unicode/UTF-8, PRIMARY, DevTools fields.

**Risks:**

- Asynchrony of X11 `SelectionNotify` and Wayland `data_offer.receive`: without non-blocking handling UI may hang — plan timeouts and fallback.
- Binary size limit < 1 MB: check size after each iteration (`wc -c assemblium`).
- Conflict of `Ctrl+Shift+C` with DOM picker and global hotkeys — cover with scenarios 16–17.
- No UTF-8 in current keyboard mapping: for P0 ASCII + correct UTF-8 paste from clipboard is enough; full Unicode input — P1.
- Debugging pure NASM: use `assemblium-debug` and `scripts/debug.sh`, check absence of crashes under `gdb`/logs.