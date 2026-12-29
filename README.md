# vt100

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency **VT100 / xterm-256color / 24-bit TrueColor** terminal emulator (foundation for `lin-bastion` WebSSH). 100% pure safe Lin (zero `unsafe`, zero FFI, zero external dependencies), compatible with native (`x86_64` / `aarch64`), `wasm32-wasi`, and `js-none`.

## Installation

```toml
[dependencies]
"lin-community/vt100" = "0.1.2"
```

Requires Lin `>=0.22.0-rc.1`.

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

Measured with `lin bench . --opt speed --samples 5 --time 200ms` on `aarch64-macos` (`Lin 0.22.0-rc.1`, 100% pure safe Lin, **`0 unsafe`**, **all 4 benchmarks `0 B / 0 allocs/op`**; optimizations: `O(rows)` logical `rowOrder` rotation on scroll, bulk `AppendSlice` scrollback ring copy, outlined 3-byte UTF-8/CJK & CSI SGR fast paths, inline CR/LF Ground handling):

| Benchmark | Baseline (`0.1.1`) | Optimized (`0.1.2`) | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedAsciiLog64KB` | `4.8 ms` (`13.0 MB/s`) | **`785.1 us`** | **`6.11×`** | **`79.7 MB/s`** | **`0 B`** | **`0`** |
| `BenchScrollback10kLines` | `25.4 ms` (`4.9 MB/s`) | **`5.0 ms`** | **`5.08×`** | **`24.6 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedUtf8Cjk16KB` | `2.3 ms` (`6.8 MB/s`, `148.9 KB / 73a`) | **`495.6 us`** | **`4.64×`** | **`31.6 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedAnsiColored32KB` | `3.8 ms` (`8.3 MB/s`, `356.3 KB / 175a`) | **`1.4 ms`** | **`2.71×`** | **`23.0 MB/s`** | **`0 B`** | **`0`** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
