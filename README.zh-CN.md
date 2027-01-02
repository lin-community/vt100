# vt100

[English](README.md) | 简体中文

纯 Lin 零依赖 **VT100 / xterm-256color / 24-bit TrueColor** 终端仿真核（`lin-bastion` WebSSH 核心底座）。100% 纯安全 Lin（零 `unsafe`、零 FFI、零外部依赖），兼容原生（`x86_64` / `aarch64`）、`wasm32-wasi` 与 `js-none`。

## 安装

```toml
[dependencies]
"lin-community/vt100" = "0.1.4"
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
- **主屏 / 备用屏 / 环形回滚缓冲（`src/screen*.lin`）**：
  - 模块化拆分：`screen.lin`（核心状态与公开 API）、`screen_buffer.lin`（网格变更、`O(rows)` 行序滚动与回滚环）、`screen_sgr.lin`（SGR 与 DEC 私有模式）、`screen_csi.lin`（CSI/OSC/C0 分发）、`screen_feed.lin`（流式 VT500/UTF-8 驱动）、`screen_fast.lin`（统一 Ground 快路径）、`screen_render.lin`（文本提取与 FNV-1a 哈希）。
  - 硬边界视口（`MAX_COLS = 512`、`MAX_ROWS = 256`）与可复用环形回滚缓冲（`MAX_SCROLLBACK = 10000`，满环后零堆分配复用）。
  - 备用屏（`?1049h/l`、`?47h/l`、`?1047h/l`）、光标保存恢复、`DECSTBM`（`CSI r`）滚动区域、自动换行（`?7`）、光标显隐（`?25`）、括号粘贴（`?2004`）。
  - 完整 CSI 指令集、剥离控制字符的 OSC `0`/`2` 标题、脏行追踪（`IsRowDirty`/`ClearDirty`）、安全 `Resize` 与确定性 FNV-1a `ScreenHash64()`。

## 基准测试

实测环境：`aarch64-macos`、`Lin 0.22.0`、`lin bench --opt speed --time 100ms --samples 3 --compare pre_opt .`（100% 纯安全 Lin、**`0 unsafe`**，全部 4 项 **`0 B / 0 allocs/op`**；`0.1.4` 优化：按物理行追踪 `rowUsed`/`rowHasWide` 实现稀疏行清空与裁剪回滚拷贝、统一 Ground 快路径内联 CR/LF/SGR/3-4 字节 UTF-8 与默认样式直写码点、`match` SGR 跳转表与 ASCII/CJK 优先 `CharDisplayWidth`）：

| 基准项 | 基线 (`0.1.3`) | 优化后 (`0.1.4`) | 降幅 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFeedAsciiLog64KB` | `963.0 us` (`65.0 MB/s`) | **`630.0 us`** | **`-34.6%`** | **`99.3 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedAnsiColored32KB` | `1.7 ms` (`18.1 MB/s`) | **`504.8 us`** | **`-70.7%`** | **`61.9 MB/s`** | **`0 B`** | **`0`** |
| `BenchFeedUtf8Cjk16KB` | `601.5 us` (`26.0 MB/s`) | **`288.0 us`** | **`-52.1%`** | **`54.4 MB/s`** | **`0 B`** | **`0`** |
| `BenchScrollback10kLines` | `6.0 ms` (`20.7 MB/s`) | **`4.6 ms`** | **`-23.5%`** | **`27.1 MB/s`** | **`0 B`** | **`0`** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
