# vt100

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency **VT100 / xterm-256color / 24-bit TrueColor** terminal emulator (foundation for `lin-bastion` WebSSH). 100% pure safe Lin (zero `unsafe`, zero FFI, zero external dependencies), compatible with native (`x86_64` / `aarch64`), `wasm32-wasi`, and `js-none`.

## Installation

```toml
[dependencies]
"lin-community/vt100" = "0.1.0"
```

Requires Lin `>=0.22.0`.

## Features

- **VT500 Streaming Parser (`src/parser.lin`)**:
  - Full Paul Williams state machine (`Ground`, `Escape`, `EscapeIntermediate`, `CsiEntry`, `CsiParam`, `CsiIntermediate`, `CsiIgnore`, `OscString`, `DcsPassthrough`, `SosPmApcString`).
  - Streaming incremental UTF-8 decoder (identical output even when fed 1 byte at a time; malformed/overlong/truncated bytes replaced with `U+FFFD`).
  - Hard security caps against escape bombs: `MAX_CSI_PARAMS = 16`, `MAX_CSI_PARAM_VAL = 65535`, `MAX_CSI_INTERM = 4`, `MAX_OSC_LEN = 4096`.
- **Compact Cell & Color Model (`src/cell.lin`)**:
  - `TermColor`: `Default`, `Indexed(U8)` (ANSI-16 / xterm-256), `Rgb(U8, U8, U8)` (24-bit TrueColor).
  - Style bitmask: Bold, Dim, Italic, Underline, Blink, Inverse, Hidden, Strikethrough.
  - East-Asian CJK wide & Emoji width-2 handling with continuation placeholder cells (`width == 0`), right-edge wrap, and orphan partner clearing.
- **Screen, Alternate Buffer & Scrollback Ring (`src/screen.lin`)**:
  - Bounded viewport (`MAX_COLS = 512`, `MAX_ROWS = 256`) and reusable circular scrollback buffer (`MAX_SCROLLBACK = 10000`, zero per-line heap allocation once full).
  - Alternate screen (`?1049h`/`l`, `?47h`/`l`, `?1047h`/`l`), cursor save/restore (`ESC 7`/`8`, `CSI s`/`u`), `DECSTBM` scroll margins (`CSI r`), auto-wrap (`?7`), cursor visibility (`?25`), bracketed paste (`?2004`).
  - Full CSI suite (`CUU`/`CUD`/`CUF`/`CUB`/`CNL`/`CPL`/`CHA`/`VPA`/`CUP`/`HVP`/`ED`/`EL`/`IL`/`DL`/`ICH`/`DCH`/`ECH`/`SU`/`SD`/`SGR`/`DSR 6n`).
  - Control-character-stripped OSC `0`/`2` title, dirty-row tracking (`IsRowDirty`/`ClearDirty`), safe `Resize`, `PlainText()`, and deterministic FNV-1a `ScreenHash64()`.

## Benchmarks

Measured with `lin bench --samples 5 --compare p3_base .` on `aarch64-macos` (`lin 0.22.0-dev`; optimizations: Ground-state batch ASCII run fast path, scrollback ring slot reuse, hoisted `cells`/`dirty` references):

| Benchmark | Baseline (`p3_base`) | Optimized | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedAsciiLog64KB` | `15.4 ms` | `4.8 ms` | **`-68.9%`** | **`13.0 MB/s`** | `589.7 KB` (was `3.3 MB`) | `289` (was `1644`) |
| `BenchFeedAnsiColored32KB` | `7.0 ms` | `3.6 ms` | **`-48.9%`** | **`8.7 MB/s`** | `259.1 KB` (was `1.7 MB`) | `127` (was `870`) |
| `BenchFeedUtf8Cjk16KB` | `3.9 ms` | `2.2 ms` | **`-43.6%`** | **`7.0 MB/s`** | `117.6 KB` (was `971.3 KB`) | `57` (was `478`) |
| `BenchScrollback10kLines` | `67.9 ms` | `24.1 ms` | **`-64.5%`** | **`5.1 MB/s`** | **`0 B` (was `19.9 MB`)** | **`0` (was `19913`)** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
