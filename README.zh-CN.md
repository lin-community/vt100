# vt100

[English](README.md) | 简体中文

纯 Lin 零依赖 **VT100 / xterm-256color / 24-bit TrueColor** 终端仿真核（`lin-bastion` WebSSH 核心底座）。100% 纯安全 Lin（零 `unsafe`、零 FFI、零外部依赖），兼容原生（`x86_64` / `aarch64`）、`wasm32-wasi` 与 `js-none`。

## 安装

```toml
[dependencies]
"lin-community/vt100" = "0.1.0"
```

需要 Lin `>=0.22.0`。

## 核心能力

- **VT500 流式状态机（`src/parser.lin`）**：
  - 完整 Paul Williams 状态机（`Ground` / `Escape` / `EscapeIntermediate` / `CsiEntry` / `CsiParam` / `CsiIntermediate` / `CsiIgnore` / `OscString` / `DcsPassthrough` / `SosPmApcString`）。
  - 增量流式 UTF-8 解码（支持 1 字节分片逐字节 `Feed` 与整块一致，非法/过长/截断字节替换 `U+FFFD`）。
  - 转义炸弹硬上限：`MAX_CSI_PARAMS = 16`、`MAX_CSI_PARAM_VAL = 65535`、`MAX_CSI_INTERM = 4`、`MAX_OSC_LEN = 4096`。
- **紧凑 `Cell` 与色彩模型（`src/cell.lin`）**：
  - `TermColor`：`Default`、ANSI-16 / xterm-256（`Indexed`）、24-bit 真彩（`Rgb`）。
  - 完整 SGR 样式位掩码与东亚 CJK / Emoji 宽字符（`width == 2` + `width == 0` 占位、行尾自动折行、半格覆盖自动清理孤儿格）。
- **主屏 / 备用屏 / 环形回滚缓冲（`src/screen.lin`）**：
  - 硬边界视口（`MAX_COLS = 512`、`MAX_ROWS = 256`）与可复用环形回滚缓冲（`MAX_SCROLLBACK = 10000`，满环后零堆分配复用）。
  - 备用屏（`?1049h/l`、`?47h/l`、`?1047h/l`）、光标保存恢复、`DECSTBM`（`CSI r`）滚动区域、自动换行（`?7`）、光标显隐（`?25`）、括号粘贴（`?2004`）。
  - 完整 CSI 指令集、剥离控制字符的 OSC `0`/`2` 标题、脏行追踪（`IsRowDirty`/`ClearDirty`）、安全 `Resize` 与确定性 FNV-1a `ScreenHash64()`。

## 基准测试

实测环境：`aarch64-macos`、`lin 0.22.0-dev`、`lin bench --samples 5 --compare p3_base .`（优化：Ground 可打印 ASCII 批扫快路径、环形回滚槽复用、外提 `cells`/`dirty` 引用）：

| 基准项 | 优化前 (`p3_base`) | 优化后 | 提升 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedAsciiLog64KB` | `15.4 ms` | `4.8 ms` | **`-68.9%`** | **`13.0 MB/s`** | `589.7 KB`（原 `3.3 MB`） | `289`（原 `1644`） |
| `BenchFeedAnsiColored32KB` | `7.0 ms` | `3.6 ms` | **`-48.9%`** | **`8.7 MB/s`** | `259.1 KB`（原 `1.7 MB`） | `127`（原 `870`） |
| `BenchFeedUtf8Cjk16KB` | `3.9 ms` | `2.2 ms` | **`-43.6%`** | **`7.0 MB/s`** | `117.6 KB`（原 `971.3 KB`） | `57`（原 `478`） |
| `BenchScrollback10kLines` | `67.9 ms` | `24.1 ms` | **`-64.5%`** | **`5.1 MB/s`** | **`0 B`（原 `19.9 MB`）** | **`0`（原 `19913`）** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
