# vt100

[English](README.md) | 简体中文

纯 Lin 零依赖 **VT100 / xterm-256color / 24-bit TrueColor** 终端仿真核（`lin-bastion` WebSSH 核心底座）。100% 纯安全 Lin（零 `unsafe`、零 FFI、零外部依赖），兼容原生（`x86_64` / `aarch64`）、`wasm32-wasi` 与 `js-none`。

## 安装

```toml
[dependencies]
"lin-community/vt100" = "0.1.2"
```

需要 Lin `>=0.22.0-rc.1`。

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

实测环境：`aarch64-macos`、`Lin 0.22.0-rc.1`、`lin bench . --opt speed --samples 5 --time 200ms`（100% 纯安全 Lin、**`0 unsafe`**，全部 4 项 **`0 B / 0 allocs/op`**；优化：`O(rows)` 逻辑行序 `rowOrder` 滚动旋转、回滚环 `AppendSlice` 批量拷贝、3 字节 UTF-8/CJK 与 CSI SGR 批处理快路径、Ground 内联 CR/LF 处理）：

| 基准项 | 基线 (`0.1.1`) | 优化后 (`0.1.2`) | 加速比 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedAsciiLog64KB` | `4.8 ms` (`13.0 MB/s`) | **`785.1 us`** | **`6.11×`** | **`79.7 MB/s`** | **`0 B`** | **`0`** |
| `BenchScrollback10kLines` | `25.4 ms` (`4.9 MB/s`) | **`5.0 ms`** | **`5.08×`** | **`24.6 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedUtf8Cjk16KB` | `2.3 ms` (`6.8 MB/s`, `148.9 KB / 73a`) | **`495.6 us`** | **`4.64×`** | **`31.6 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedAnsiColored32KB` | `3.8 ms` (`8.3 MB/s`, `356.3 KB / 175a`) | **`1.4 ms`** | **`2.71×`** | **`23.0 MB/s`** | **`0 B`** | **`0`** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
