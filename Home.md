# BBClaw Wiki

BBClaw 是基于 [OpenClaw](https://github.com/nicepkg/openclaw) 生态的第三方硬件节点，面向本地优先的低延迟语音与通知交互。

## 功能

| 模块 | 功能 |
|------|------|
| **音频** | ASR 语音识别、VAD 语音活动检测 |
| **显示** | 1.47″ ST7789（320×172 横屏）、LVGL |
| **交互** | PTT 按键控制、触觉反馈（马达） |
| **连接** | WiFi 入网、Adapter / Cloud 配对 |

## 硬件

- **MCU**：ESP32-S3
- **音频**：ES8311 CODEC / INMP441 MEMS 麦克风
- **显示**：1.47″ ST7789，横屏 320×172
- **交互**：PTT 按键、振动马达

## 快速开始

```bash
git clone https://github.com/zhoushoujianwork/bbclaw.git
cd bbclaw
make -C firmware init      # 首次：目标 esp32s3 + 生成 sdkconfig
make -C firmware build
make -C firmware flash
make -C firmware monitor
```

详细步骤请看 👉 [使用手册](使用手册)

## 文档导航

### 快速入门
- [使用手册](使用手册) — 从零开始：烧录固件、安装 Adapter、验证连接

### 架构设计
- [系统架构](系统架构) — 固件、Adapter、Cloud、Gateway 的关系与数据流
- [公网模式](公网模式) — 随时随地使用 BBClaw

### 技术文档
- [AI 工具调用展示](AI-工具调用展示) — AI 调用工具时的实时过程反馈方案

### 硬件
- [INMP441 麦克风](INMP441-麦克风) — INMP441 MEMS 麦克风规格与配置

## 相关链接

- [GitHub 仓库](https://github.com/zhoushoujianwork/bbclaw)
- [Releases 下载](https://github.com/zhoushoujianwork/bbclaw/releases)
- [BBClaw Cloud](https://bbclaw.daboluo.cc)
