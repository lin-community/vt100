# vt100

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency **VT100 / xterm-256color / 24-bit TrueColor** terminal emulator (foundation for `lin-bastion` WebSSH). 100% pure safe Lin (zero `unsafe`, zero FFI, zero external dependencies), compatible with native (`x86_64` / `aarch64`), `wasm32-wasi`, and `js-none`.

## Installation

```toml
[dependencies]
"lin-community/vt100" = "0.1.4"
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
- **Screen, Alternate Buffer & Scrollback Ring (`src/screen*.lin`)**:
  - Clean modular split across `screen.lin` (core state & API), `screen_buffer.lin` (grid mutation, `O(rows)` scroll rotation & scrollback ring), `screen_sgr.lin` (SGR & DEC private modes), `screen_csi.lin` (CSI/OSC/C0 dispatch), `screen_feed.lin` (streaming VT500/UTF-8 driver), `screen_fast.lin` (unified Ground fast path), and `screen_render.lin` (`RowText`/`PlainText`/`ScreenHash64`).
  - Bounded viewport (`MAX_COLS = 512`, `MAX_ROWS = 256`) and reusable circular scrollback buffer (`MAX_SCROLLBACK = 10000`, zero per-line heap allocation once full).
  - Alternate screen (`?1049h`/`l`, `?47h`/`l`, `?1047h`/`l`), cursor save/restore (`ESC 7`/`8`, `CSI s`/`u`), `DECSTBM` scroll margins (`CSI r`), auto-wrap (`?7`), cursor visibility (`?25`), bracketed paste (`?2004`).
  - Full CSI suite (`CUU`/`CUD`/`CUF`/`CUB`/`CNL`/`CPL`/`CHA`/`VPA`/`CUP`/`HVP`/`ED`/`EL`/`IL`/`DL`/`ICH`/`DCH`/`ECH`/`SU`/`SD`/`SGR`/`DSR 6n`).
  - Control-character-stripped OSC `0`/`2` title, dirty-row tracking (`IsRowDirty`/`ClearDirty`), safe `Resize`, `PlainText()`, and deterministic FNV-1a `ScreenHash64()`.

## Benchmarks

Measured with `lin bench --opt speed --time 100ms --samples 3 --compare pre_opt .` on `aarch64-macos` (`Lin 0.22.0`, 100% pure safe Lin, **`0 unsafe`**, **all 4 benchmarks `0 B / 0 allocs/op`**; `0.1.4` optimizations: per-row `rowUsed`/`rowHasWide` tracking for trimmed scrollback copies & sparse row clears, unified Ground fast loop with inline CR/LF/SGR/3-4-byte UTF-8 & default-attr direct codepoint writes, `match` SGR jump table, and ASCII/CJK-first `CharDisplayWidth`):

| Benchmark | Baseline (`0.1.3`) | Optimized (`0.1.4`) | Delta | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedAsciiLog64KB` | `963.0 us` (`65.0 MB/s`) | **`630.0 us`** | **`-34.6%`** | **`99.3 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedAnsiColored32KB` | `1.7 ms` (`18.1 MB/s`) | **`504.8 us`** | **`-70.7%`** | **`61.9 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedUtf8Cjk16KB` | `601.5 us` (`26.0 MB/s`) | **`288.0 us`** | **`-52.1%`** | **`54.4 MB/s`** | **`0 B`** | **`0`** |
| `BenchScrollback10kLines` | `6.0 ms` (`20.7 MB/s`) | **`4.6 ms`** | **`-23.5%`** | **`27.1 MB/s`** | **`0 B`** | **`0`** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
