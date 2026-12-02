# Weekend Build Plan — `minied` Terminal Text Editor

> The end state the whole atlas exists to reach: a map node turned into a buildable weekend project.
> A weekend editor works best when the scope stays disciplined — a **small, clean core** that opens,
> edits, scrolls, and saves plain text, plus **one personal twist** (a JSONL session/focus log) and
> **zero external TUI/UI frameworks**.

## 1. Architecture & Module Layout

Keep input, document state, and rendering decoupled so you can test buffer and cursor logic without
a live terminal:

- **`terminal`** — raw-mode enter/restore (on exit/panic/`SIGINT`/`SIGWINCH`), query size, read bytes/escapes.
- **`buffer`** — holds lines/chars, tracks cursor `(row,col)` + preferred column, insert/delete, line split/join, dirty flag.
- **`renderer`** — computes `row_offset`/`col_offset`, builds an ANSI frame buffer, writes in one buffered pass.
- **`app` / `session_log`** — maps keys to actions, tracks editing time/keystrokes, appends JSONL session records (the Twist).

```
minied/
├── Cargo.toml                  # zero TUI-framework deps (std + a minimal raw-mode helper)
├── README.md                   # usage, keybindings, session-log schema, design notes
├── src/
│   ├── main.rs                 # CLI arg parsing, entry/cleanup guard, event loop
│   ├── terminal.rs             # raw mode enter/restore, size query, byte reader
│   ├── key_parser.rs           # state-machine parser for ASCII/control/ANSI escape sequences
│   ├── buffer.rs               # line storage, cursor/preferred_col, insert/delete/split/join, load/save
│   ├── renderer.rs             # viewport offsets, ANSI cursor/clear/status rendering, frame buffer
│   └── session_log.rs          # active edit timer, idle pause, insert/delete/save counters, JSONL writer
└── tests/
    ├── buffer_tests.rs         # pure buffer, cursor clamp, line split/join, save/load
    └── key_parser_tests.rs     # partial escape reads, arrow/Home/End/Delete, Ctrl combos
```

**Isolation boundary:** `buffer.rs` and `key_parser.rs` must not import `terminal.rs` or
`renderer.rs`, so editing and input parsing are deterministic and testable without a TTY.

## 2. Data Structures

For a weekend build under ~600-800 lines, choose the simplest structure that still teaches trade-offs:

- **Recommended — Line Array (`Vec<String>` / array of lines):** each line is its own buffer with
  newlines stripped in memory, written back on save. Easy `(row,col)` indexing, simple vertical/horizontal
  scrolling, clean `Enter` split and `Backspace`-at-col-0 join. **Trade-off to note:** mid-list line
  insertion shifts pointers (`O(N)` lines), and huge single lines cost more — which is exactly why
  Helix/Neovim later move to ropes, piece tables, or gap buffers.
- **Cursor & viewport state:** `cursor_row`, `cursor_col`, `preferred_col` (restores column when moving
  across shorter lines), `row_offset`, `col_offset`.
- **Session twist (`SessionStats` → JSONL):** track `session_start`, `active_seconds` (pause if idle >
  2 min), `chars_inserted`, `chars_deleted`, `saves`; append one JSON object per session/save to
  `~/.local/share/minied/sessions.jsonl`.

## 3. ANSI Key-Parser (explicit state machine)

Raw-mode keypresses arrive as **one byte** (`'a'`, `13` Enter, `127`/`8` Backspace, `19` Ctrl+S,
`17` Ctrl+Q) or a **multi-byte escape sequence** starting `0x1B`. Because SSH/terminal links can split
escape bytes across reads, model the parser as a state machine rather than assuming a full read.

- **`Ground`** — `0x1B`→`Escape`; `0x00..=0x1F`→control chars; `0x7F`→Backspace; `0x20..=0x7E`→`Char`.
- **`Escape`** — `'['`→`Csi`; `'O'`→`Ss3`; timeout (~50 ms) with no byte→emit `Esc`; else `Alt+<byte>`/unknown.
- **`Csi`** — read params (`0x30..=0x3F`) and intermediates (`0x20..=0x2F`) until final (`0x40..=0x7E`);
  `A/B/C/D`→arrows, `H`→Home, `F`→End, `~` with `3/5/6`→Delete/PageUp/PageDown; cap buffer at ~32 bytes.
- **`Ss3`** — single final byte (`H`→Home, `F`→End), return to `Ground`.

Key event type: `Char(char) | Enter | Backspace | Delete | Left/Right/Up/Down | Home/End/PageUp/PageDown | Ctrl(char) | Alt(char) | Esc | Unknown(Vec<u8>)`.

## 4. Unit-Test Checklist

**Buffer & cursor:**
- [ ] Empty buffer = `[""]`, cursor `(0,0)`, `dirty == false`
- [ ] Inserting chars advances `cursor_col`, sets `dirty == true`
- [ ] `preferred_col` restored when moving down a short line back onto a longer one
- [ ] Vertical clamp: Up at row 0 / Down at last row = no panic
- [ ] `Enter` split mid-line; `Backspace` at col>0 deletes prev char; at col==0 joins lines; at (0,0) no-op
- [ ] Delete under cursor; join next line at EOL; no-op at very end
- [ ] Load/save round-trip: strip `\n`/`\r\n` on load, write `\n`-joined, clear dirty

**Key parser:**
- [ ] Single ASCII & control keys (incl. Backspace `0x7F` and `0x08`, Ctrl+S/Q)
- [ ] CSI arrows/nav + `\x1b[3~` Delete
- [ ] Chunked escape (`\x1b`, `[`, `A` across feeds → one `Up`, no spurious Esc/'A')
- [ ] SS3 `\x1bOH`/`\x1bOF`; lone `Esc` timeout emits `Esc`; malformed/truncated input doesn't hang

**Session log & edge cases:**
- [ ] One valid JSONL object per session/save (`\n`-terminated) with timestamp, duration, edits, file
- [ ] Idle pause stops accumulating active seconds until next key
- [ ] Missing file → new buffer; unwritable path → clear status error, no crash

## 5. Day 1 vs. Day 2

1. **Day 1 AM (2–3 h):** skeleton + raw mode; enter raw, read single keys/escapes, restore terminal on exit/Ctrl+C.
2. **Day 1 PM (3–4 h):** buffer, cursor bounds + `preferred_col`, insert/delete, line split/join, save to disk.
3. **Day 2 AM (2–3 h):** viewport scrolling, status bar, buffer unit tests (empty/join/backspace/save).
4. **Day 2 PM (2–3 h):** session-log twist, `SIGWINCH` resize, missing/read-only/long-line edge cases.

## 6. Definition of Done

- Open, edit, scroll (h/v), save, quit cleanly — no corrupted terminal state.
- Buffer mutations and cursor bounds covered by automated tests independent of terminal I/O.
- Every session leaves a clean, append-only JSONL entry with real session telemetry.
