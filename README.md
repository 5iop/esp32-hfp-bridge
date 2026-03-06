# ESP32 HFP UART Audio Bridge

把 ESP32 作为 HFP Hands-Free（HF）客户端，连接手机/AG 后，将通话音频通过 UART2 与 PC 双向桥接，并使用本地 I2S DAC（PCM5102）监听通话双方声音。

## 1. 项目在做什么

本项目基于 ESP-IDF `hfp_hf` 示例改造，核心目标是把 HFP 通话链路拆成三路：

1. 蓝牙通话音频（AG -> ESP32 -> PC）
2. PC 注入上行音频（PC -> ESP32 -> AG）
3. 控制命令通道（挂断、DTMF、音频开关、状态查询）

当前实现同时支持：

- ESP32 控制台命令（`con`/`ac`/`k` 等）
- PC 侧串口控制命令（`hangup`/`dtmf:X`/`query_call` 等）
- I2S DAC（PCM5102）本地监听通话双方声音（UART 上行 + BT 下行混音）

## 2. 关键特性

- 自动蓝牙发现并连接目标设备（按设备名匹配）
- HFP 音频走 HCI 回调（应用层可拿到 SCO 数据）
- UART2 全双工音频桥接（COBS 帧封装）
- 控制/状态文本事件复用在同一 UART 协议（`dir=2`）
- I2S 输出支持三种路由：`MIXED` / `UART_ONLY` / `BT_ONLY`
- 提供 Python 工具脚本用于收音频、放音频、麦克风注入、控制命令

## 3. 架构总览

```text
手机/AG <==HFP==> ESP32
                   |\
                   | \__ I2S(PCM5102) 本地监听双方声音
                   |
                   +== UART2 (COBS frames) <==> PC 脚本
                         - dir=0: 下行音频
                         - dir=1: 上行音频
                         - dir=2: 控制/状态文本
```

## 4. 代码结构

- `main/main.c`
  - 系统入口、蓝牙栈初始化、自动发现并连接目标设备、控制台 REPL 启动
- `main/bt_app_hf.c`
  - HFP 事件处理、音频上下行回调、UART 控制命令解析与执行
- `main/uart_audio.c`
  - UART 协议编解码、上下行 ringbuffer、统计与回压策略
- `main/i2s_output.c`
  - I2S 输出（PCM5102）
- `main/audio_mixer.c`
  - UART 上行与 BT 下行的混音任务
- `tools/hfp_uart_bridge.py`
  - PC 测试脚本（抓下行、播放、麦克风注入、控制命令）
- `tools/uart_pcm16_injector.py`
  - 发送生成的扫频音到上行链路
- `tools/uart_speaker_loopback_injector.py`
  - 抓系统扬声器 loopback 后注入上行（依赖 numpy/soxr）

## 5. 前置条件

- ESP32 开发板（Classic BT 可用）
- ESP-IDF（建议 5.x）
- UART 转串口工具（3.3V TTL）
- 可选：PCM5102（I2S DAC）
- Python 3.9+

## 6. 默认硬件引脚（基于 ESP32-DevKitC）

以下引脚分配在 ESP32-DevKitC 上开发与验证；若使用其他开发板，请按实际可用管脚调整。

### UART2（音频桥）

- `TX = GPIO17`
- `RX = GPIO16`
- `baud = 1500000`

### I2S（PCM5102）

- `BCLK = GPIO26`
- `WS/LRCK = GPIO22`
- `DIN = GPIO25`（ESP32 `DOUT` 接 PCM5102 `DIN`）
- `FMT = GND`（标准 I2S / Philips）
- `XSMT = 3.3V`（取消静音）
- `SCK/MCLK = NC`（本工程未使用 MCLK）
- `VCC` / `GND`：按模块规格供电并与 ESP32 共地

> 电平均为 3.3V，需共地。

## 7. 蓝牙行为说明

- 启动后自动扫描并查找设备名：`ESP32_HFP_BRIDGE`
- 找到后自动 `esp_hf_client_connect()`
- SLC 建立后会尝试把麦克风/扬声器音量更新到 15（避免某些 AG 侧增益为 0）

如需改目标设备名，修改 `main/main.c` 里的 `remote_device_name`。

## 8. UART 协议

每个包在 COBS 解码前的原始结构：

```text
dir:1 byte, seq:2 bytes(LE), len:2 bytes(LE), payload:len bytes
```

再做：

```text
COBS(raw_packet) + 0x00 (frame delimiter)
```

### `dir` 定义

- `0`: 下行音频（AG -> ESP32 -> PC）
- `1`: 上行音频（PC -> ESP32 -> AG）
- `2`: 控制/状态文本

## 9. PC 脚本使用

### 9.1 安装依赖

测试脚本最小依赖（仅串口收发/控制，不含本地音频）：

```bash
pip install pyserial
```

如果使用 `--play` 或 `--mic`：

```bash
pip install sounddevice
```

如果使用扬声器 loopback 注入脚本：

```bash
pip install sounddevice numpy soxr
```

### 9.2 测试脚本（`tools/hfp_uart_bridge.py`）

最小可运行示例（不依赖 `sounddevice`）：

```bash
python tools/hfp_uart_bridge.py \
  --port COM17 \
  --baud 1500000 \
  --dump-downlink downlink.bin \
  --stats
```

启用本地播放与麦克风注入示例（需要 `sounddevice`）：

```bash
python tools/hfp_uart_bridge.py \
  --port COM17 \
  --baud 1500000 \
  --dump-downlink downlink.bin \
  --play \
  --mic \
  --stdin-cmd \
  --stats
```

常用参数：

- `--play`：播放下行音频
- `--mic`：采集麦克风并注入上行
- `--ul-chunk-bytes`：上行分包字节数（默认 240）
- `--cmd <cmd>`：启动时发送控制命令（可重复）
- `--stdin-cmd`：运行中从 stdin 输入控制命令

### 9.3 可用控制命令（PC -> ESP，`dir=2`）

- `hangup` / `hu`
- `dtmf:<0-9*#A-D>`
- `audio_on`
- `audio_off`
- `query_call` / `status` / `qs`

### 9.4 ESP 反馈事件（`dir=2`）

常见文本：

- `evt:slc_connected`
- `evt:audio_connected`
- `evt:audio_disconnected`
- `evt:call_active`
- `evt:call_idle`
- `resp:hangup ok|no_call`
- `resp:dtmf ok|no_call`
- `state:conn=... audio=... call=... setup=... held=... summary=...`

### 9.5 `tools` 目录其他脚本与用法

- `tools/uart_pcm16_injector.py`
- 用途：向 `dir=1` 上行链路持续注入内置扫频音（约 1 秒一轮），用于验证上行链路和本地 I2S 监听。
- 示例：

```bash
python tools/uart_pcm16_injector.py --port COM17 --baud 1500000
```

- 可选：`--play` 在 PC 本地同步播放注入的测试音。

- `tools/uart_speaker_loopback_injector.py`
- 用途：采集系统扬声器回环音频（loopback），实时重采样后注入 `dir=1` 上行链路。
- 依赖：`sounddevice`, `numpy`, `soxr`, `pyserial`
- 示例：

```bash
python tools/uart_speaker_loopback_injector.py --port COM17 --baud 1500000
```

- 可选：`--device <设备索引或名称>` 指定 loopback 输入设备。

## 10. ESP 控制台命令（串口 monitor 内）

启动后提示符为 `hfp_hf>`，可用命令包括：

- 连接控制：`con`, `dis`, `cona`, `disa`
- 通话控制：`ac`, `rc`, `d <num>`, `rd`, `dm <index>`
- 查询：`qop`, `qc`, `rs`, `rv`
- 其他：`vron`, `vroff`, `vu <tgt> <vol>`, `rh <btrh>`, `k <dtmf>`

输入 `help` 查看说明。

## 11. I2S 路由与调参

在 `main/uart_audio.c`：

- `UART_AUDIO_I2S_ROUTE_MIXED`：混合 UART 上行 + BT 下行（默认，用于监听通话双方）
- `UART_AUDIO_I2S_ROUTE_UART_ONLY`
- `UART_AUDIO_I2S_ROUTE_BT_ONLY`

在 `main/i2s_output.h`：

- `I2S_OUTPUT_ALWAYS_ON`：当前为 `1`，表示开机初始化 I2S
- `I2S_OUTPUT_USE_TEST_TONE`：设为 `1` 输出内置测试音；设为 `0` 走业务音频（当前为 `0`）

## 12. 已知限制

- 语音链路按 `16 kHz` 单声道 `PCM16LE` 设计与测试，当前仅保证 `16k` 宽带语音场景。
- 不支持音乐音频类配置文件，如 `A2DP`、`AVRCP`（本工程定位是 HFP 通话桥接）。
- 仅实现 HFP `HF`（Hands-Free）角色，不提供 HFP `AG` 角色能力。
- 仅支持单路通话音频桥接，不支持多设备并发通话或多路混音会话管理。
- UART 桥接参数为固定实现（UART2 + 1500000 baud + COBS 帧协议），未实现自适应协商。
- 音频链路为低时延优先策略：拥塞时会丢旧包，不保证无损传输与严格时钟同步。
- 控制通道为明文文本命令（`dir=2`），未实现鉴权、加密和访问控制。
- 未集成完整音频处理链（AEC/NS/AGC），复杂声学环境下通话质量依赖外部设备与环境。
- 目前默认按单板场景验证，未覆盖跨平台/跨串口驱动组合的完整兼容性矩阵。
