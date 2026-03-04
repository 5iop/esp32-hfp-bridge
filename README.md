| Supported Targets | ESP32 |
| ----------------- | ----- |

# 免提客户端（Hands-Free Client）

本示例通过一组命令，演示如何使用 Hands-Free Client 组件的 API 以及其对应效果。你可以使用该示例与实现了 Hands-Free Audio Gateway（HF-AG，免提音频网关）的设备通信（例如智能手机）。

本工程已改造为通过 UART2 将通话音频桥接到 PC（下行播放 + 上行麦克风注入），不再使用板载回传/loopback。

## 如何使用本示例

### 硬件要求

本示例设计用于常见的 ESP32 开发板，例如 ESP32-DevKitC。运行时需要连接到 AG 设备，该 AG 可以运行在智能手机上，也可以运行在另一块烧录了 ESP-IDF `hfp_ag`（Hands Free Audio Gateway）示例的 ESP32 开发板上。

### 配置工程

打开工程配置菜单：

```bash
idf.py menuconfig
```

### HFP 的特殊配置

#### 数据通路（Data Path）

ESP32 HFP 支持两种音频数据通路：PCM 和 HCI。

默认配置为 `PCM`。如果你想使用 `vHCI`，需要在编译和烧录前先配置数据通路。

- `PCM`：使用 PCM 时，音频流会从蓝牙控制器输出到你在示例中指定的 GPIO 引脚，你需要通过 I2S 端口把这些 GPIO 引脚连接到扬声器。音频数据不会经过 `Bluedroid`。在 `menuconfig` 中请选择 PCM：

    `Component config --> Bluetooth controller --> BR/EDR Sync(SCO/eSCO) default data path --> PCM`

    以及

    `Component config --> Bluetooth --> Bluedroid Options --> Hands Free/Handset Profile --> audio(SCO) data path --> PCM`.

- `vHCI`：使用 vHCI 时，音频数据流会从蓝牙控制器经由 ESP32 上的 vHCI，再经过 Bluedroid 到达应用层。在 `menuconfig` 中请选择 vHCI：

    `Component config --> Bluetooth controller --> BR/EDR Sync(SCO/eSCO) default data path --> HCI`

    以及

    `Component config --> Bluetooth --> Bluedroid Options --> Hands Free/Handset Profile --> audio(SCO) data path --> HCI`.

### 关于音频格式

本工程的 UART2 桥接层只处理 **PCM16LE 单声道**（默认 16 kHz），PC 端脚本不再包含 mSBC 码流解析/编解码，也不依赖 ffmpeg。

### 编译与烧录

编译工程并烧录到开发板，然后运行监视工具查看串口输出：

```
idf.py -p PORT flash monitor
```

（将 `PORT` 替换为实际使用的串口名。）

（输入 ``Ctrl-]`` 退出串口监视器。）

完整的 ESP-IDF 配置和构建步骤，请参考 [Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html)。

## UART2 全双工音频桥接（本工程改造点）

本工程将 HFP 的音频数据通路切换为 HCI，并将音频以“原始字节流”方式通过 UART2 全双工传输：

- 下行（AG/手机 → ESP32 → UART2 → PC）
- 上行（PC → UART2 → ESP32 → AG/手机）

### 关键配置

1) 音频数据通路选择 HCI（否则应用层拿不到音频回调）：

- `Component config --> Bluetooth controller --> BR/EDR Sync(SCO/eSCO) default data path --> HCI`
- `Component config --> Bluetooth --> Bluedroid Options --> Hands Free/Handset Profile --> audio(SCO) data path --> HCI`

2) 本工程只要求数据通路为 HCI；桥接层输出/注入均为 PCM。

### UART2 参数

- UART：UART2
- 波特率：2000000
- 仅 TX/RX（无 RTS/CTS）
- 默认引脚：TX=GPIO17, RX=GPIO16（如接线不同请修改 [main/uart_audio.c](main/uart_audio.c)）

### PC 端 Python 示例（COM17）

脚本会从串口读取下行音频并落盘到 `downlink.bin`，并支持：

- `--play`：在本机实时播放下行音频（PCM16LE）
- `--mic`：采集本机麦克风并注入上行音频（PCM16LE）

依赖：

```bash
pip install pyserial sounddevice
```

运行：

```bash
python tools/hfp_uart_bridge.py --port COM17 --baud 2000000 --dump-downlink downlink.bin
```

可选：

- `--play`：播放下行
- `--mic`：麦克风上行注入

## 示例输出

运行本示例后，最开始会打印如下说明：

```
Type 'help' to get the list of commands.
Use UP/DOWN arrows to navigate through command history.
Press TAB when typing command name to auto-complete.

 ==================================================
 |       Steps to test hfp_hf                     |
 |                                                |
 |  1. Print 'help' to gain overview of commands  |
 |  2. Setup a service level connection           |
 |  3. Run hfp_hf to test                         |
 |                                                |
 =================================================

```

### 服务级连接与断开

你可以输入 `con` 与 AG 设备建立服务级连接，日志示例如下：

```
connect
W (79632) BT_APPL: new conn_srvc id:27, app_id:1
I (79642) BT_HF: APP HFP event: CONNECTION_STATE_EVT
I (79642) BT_HF: --connection state connected, peer feats 0x0, chld_feats 0x0
I (79792) BT_HF: APP HFP event: CALL_IND_EVT
I (79792) BT_HF: --Call indicator NO call in progress
I (79792) BT_HF: APP HFP event: CALL_SETUP_IND_EVT
I (79802) BT_HF: --Call setup indicator NONE
I (79802) BT_HF: APP HFP event: NETWORK_STATE_EVT
I (79812) BT_HF: --NETWORK STATE available
I (79812) BT_HF: APP HFP event: SIGNAL_STRENGTH_IND_EVT
I (79822) BT_HF: -- signal strength: 4
I (79822) BT_HF: APP HFP event: ROAMING_STATUS_IND_EVT
I (79832) BT_HF: --ROAMING: inactive
I (79832) BT_HF: APP HFP event: BATTERY_LEVEL_IND_EVT
I (79842) BT_HF: --battery level 3
I (79842) BT_HF: APP HFP event: CALL_HELD_IND_EVT
I (79852) BT_HF: --Call held indicator NONE held
I (79852) BT_HF: APP HFP event: CONNECTION_STATE_EVT
I (79862) BT_HF: --connection state slc_connected, peer feats 0x16e, chld_feats 0x0
I (79872) BT_HF: APP HFP event: INBAND_RING_TONE_EVT
I (79872) BT_HF: --inband ring state Provided
```

**注意：只有在 Hands-Free Profile（HFP）服务初始化完成，并且 HF 单元与 AG 设备之间已建立服务级连接后，其他命令才可用。**

你可以输入 `dis` 与当前已连接的 AG 设备断开，日志示例如下：

```
disconnect
W (93702) BT_RFCOMM: port_rfc_closed RFCOMM connection in state 3 closed: Closed (res: 19)
W (93712) BT_APPL: BTA_HF_CLIENT_SCO_SHUTDOWN_ST: Ignoring event 3
I (93712) BT_HF: APP HFP event: CONNECTION_STATE_EVT
I (93712) BT_HF: --connection state disconnected, peer feats 0x0, chld_feats 0x0
```

### 音频连接与断开

你可以输入 `cona` 建立 HF 单元与 AG 设备之间的音频连接。日志示例如下：

```
connect audio
I (117232) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (117232) BT_HF: --audio state connecting
E (117262) BT_BTM: btm_sco_connected, handle 181
I (117262) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (117262) BT_HF: --audio state connected
```

你也可以输入 `disa` 关闭音频数据流。日志示例如下：

```
disconnect audio
I (133262) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (133262) BT_HF: --audio state disconnected
```
#### 建立音频连接的场景

- Answer an incoming call
- Enable voice recognition
- Dial an outgoing call

#### 断开音频连接的场景

- Reject an incoming call
- Disable the voice recognition

#### 编解码器选择

ESP32 同时支持 CVSD 和 mSBC 编解码器。HF 单元与 AG 设备会在服务级连接阶段交换能力并决定使用哪种编解码器。同时，编解码器选择也取决于你在 `menuconfig` 中的配置。

由于 CVSD 是 HFP 默认编解码器，这里仅列出使用 mSBC 的场景：

- 如果你在 `menuconfig` 中启用了 `BT_HFP_WBS_ENABLE`，则可使用 mSBC。
- 如果 HF 单元与 AG 都支持 mSBC，且 `BT_HFP_WBS_ENABLE` 已启用，ESP32 会选择 mSBC。
- 如果使用 PCM 数据通路，则 mSBC 不可用。

### 接听或拒接来电

#### 接听来电

你可以输入 `ac` 接听来电，日志示例如下：

```
Answer call
I (197102) BT_HF: APP HFP event: AT_RESPONSE
I (197102) BT_HF: --AT response event, code 0, cme 0
E (197232) BT_BTM: btm_sco_connected, handle 181
I (197232) BT_HF: APP HFP event: CALL_IND_EVT
I (197232) BT_HF: --Call indicator call in progress
I (197232) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (197242) BT_HF: --audio state connected
```

#### 拒接来电

你可以输入 `rc` 拒接来电，日志示例如下：

```
Reject call
I (210822) BT_HF: APP HFP event: AT_RESPONSE
I (210822) BT_HF: --AT response event, code 0, cme 0
I (210842) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (210842) BT_HF: --audio state disconnected
I (210902) BT_HF: APP HFP event: CALL_IND_EVT
I (210902) BT_HF: --Call indicator NO call in progress
```

#### 拨号

本示例支持三种拨号命令：

- `d <num>` 拨打指定号码。
- `rd` 重拨上一次号码。
- `dm <index>` 拨打 AG 存储中的指定索引号码。

例如，输入 `d 186xxxx5549` 可呼叫 `186xxxx5549`，日志示例如下：

```
Dial number 186xxxx5549
E (229702) BT_BTM: btm_sco_connected, handle 181
I (229712) BT_HF: APP HFP event: CALL_SETUP_IND_EVT
I (229712) BT_HF: --Call setup indicator OUTGOING_DIALING
I (229712) BT_HF: APP HFP event: CALL_IND_EVT
I (229712) BT_HF: --Call indicator call in progress
I (229722) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (229722) BT_HF: --audio state connected
I (229732) BT_HF: APP HFP event: CALL_SETUP_IND_EVT
I (229732) BT_HF: --Call setup indicator NONE
```

#### 响应与保持（Respond and Hold）

你可以输入 `rh <btrh>` 对当前通话进行响应或保持。参数说明如下：

- `<btrh>`：0 - 保持当前通话，1 - 接听保持中的通话，2 - 结束保持中的通话。

#### 音量控制

你可以输入 `vu <tgt> <vol>` 调整扬声器或麦克风增益。参数说明如下：

- `<tgt>`：0 - 扬声器，1 - 麦克风。
- `<vol>`：0 - 15 的整数。

例如，输入 `vu 0 9` 调整扬声器音量，AG 侧日志如下：

```
I (43684) BT_APP_HF: APP HFP event: VOLUME_CONTROL_EVT
I (43684) BT_APP_HF: --Volume Target: SPEAKER, Volume 9
```

同样，`vu 1 9` 用于调整麦克风增益，AG 侧日志如下：

```
I (177254) BT_APP_HF: APP HFP event: VOLUME_CONTROL_EVT
I (177254) BT_APP_HF: --Volume Target: MICROPHONE, Volume 9
```

#### 语音识别

你可以输入 `vron` 启动 AG 的语音识别，输入 `vroff` 关闭该功能。例如输入 `vron` 后，日志示例如下：

```
Start voice recognition
I (293172) BT_HF: APP HFP event: AT_RESPONSE
I (293172) BT_HF: --AT response event, code 0, cme 0
E (293702) BT_BTM: btm_sco_connected, handle 181
I (293702) BT_HF: APP HFP event: AUDIO_STATE_EVT
I (293702) BT_HF: --audio state connecte
```

#### 查询当前运营商名称

你可以输入 `qop` 查询当前运营商名称，日志示例如下：

```
Query operator
I (339202) BT_HF: APP HFP event: CURRENT_OPERATOR_EVT
I (339202) BT_HF: --operator name: 中国联通
I (339202) BT_HF: APP HFP event: AT_RESPONSE
I (339202) BT_HF: --AT response event, code 0, cme 0
```

#### 获取用户信息

你可以输入 `rs` 获取用户信息，日志示例如下：

```
Retrieve subscriber information
I (353702) BT_HF: APP HFP event: SUBSCRIBER_INFO_EVT
I (353702) BT_HF: --subscriber type unknown, number 186xxxx5549
I (353702) BT_HF: APP HFP event: AT_RESPONSE
I (353702) BT_HF: --AT response event, code 0, cme 0
```

#### 查询当前通话状态

你可以输入 `qc` 查询当前通话状态，日志示例如下：

```
Query current call status
I (354582) BT_HF: APP HFP event: CLCC_EVT
I (354582) BT_HF: --Current call: idx 1, dir incoming, state active, mpty single, number 186xxxx5549
I (354582) BT_HF: APP HFP event: AT_RESPONSE
I (354592) BT_HF: --AT response event, code 0, cme 0
```

#### 发送 DTMF 按键码

你可以输入 `k <dtmf>` 向 AG 发送 DTMF 按键码。HF 侧日志类似：`send dtmf code: 9`，AG 侧日志示例如下：

```
I (196284) BT_APP_HF: APP HFP event: DTMF_RESPONSE_EVT
I (196284) BT_APP_HF: --DTMF code is: 9.
```

## 故障排查

如果遇到问题，请检查是否满足以下条件：

- 终端中输入命令时，应遵循命令帮助表中的格式。
- 表中的命令并非都被 AG 设备支持（例如 ESP-IDF 的 _Hands Free Audio Gateway (hfp_ag)_ 示例）。
- 如果你想用 `con` 与指定 AG 设备建立服务级连接，需要在 `bt_app.c` 中添加该 AG 的 MAC 地址，例如：`esp_bd_addr_t peer_addr = {0xb4, 0xe6, 0x2d, 0xeb, 0x09, 0x93};`
- 在建立服务级连接前，先调用 `esp_hf_client_register_callback()` 和 `esp_hf_client_init();`。

## 示例结构说明

由于 HFP 本身较复杂，本示例比其他蓝牙示例包含更多源文件。为了更直观地展示 HFP 功能，我们采用“命令-效果”方式来说明 ESP-IDF 中的 HFP API。

- 示例通过 UART 控制台响应用户命令。配置细节见 `console_uart.c`。
- 在语音接口方面，ESP32 提供了可映射到 GPIO 的 PCM 输入/输出信号。配置细节见 `gpio_pcm_config.c`。
- 如需更新命令表，请参考 `app_hf_msg_set.c`。
- 如需更新命令解析规则，请参考 `app_hf_msg_prs.c`。
- 如需更新 HF 单元响应逻辑或日志输出，请参考 `bt_app_hf.c`。
- 任务配置部分位于 `bt_app_core.c`。
