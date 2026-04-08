# 公网版 Home Adapter 部署手册

本文介绍如何在家中部署 **同一 Release 里的 `bbclaw-adapter` 二进制**，在 **`ADAPTER_MODE=cloud`** 下作为 Home Adapter 运行，让 BBClaw 设备在外出时也能通过公网使用语音助手。

> 与局域网版共用 **一个** `bbclaw-adapter-*` 可执行文件；仅通过环境变量 **`ADAPTER_MODE=cloud`** 与一组 Cloud 相关变量切换为 Home Adapter，**不需要**单独下载「home-adapter」包或 `-c` 配置文件。

---

## 架构简述

```
BBClaw 设备 --[任意网络]--> BBClaw Cloud --[WebSocket]--> Home Adapter --[WS]--> 你的 OpenClaw
```

- **BBClaw Cloud**（`bbclaw.daboluo.cc`）：公网中转，负责音频接收与 ASR
- **Home Adapter**：运行在你家中的常驻进程，连接 Cloud 接收转录文本，转发给本地 OpenClaw，再把回复回传给 Cloud
- 音频流和 ASR 在 Cloud 侧完成，Home Adapter 只处理文本

---

## 前置条件

- 一台家中常驻运行的机器（Mac mini / PC / 树莓派 / NAS 等）
- 家中网络能访问公网
- 本地已运行 [OpenClaw Gateway](https://github.com/nicepkg/openclaw)
- 已在 **https://bbclaw.daboluo.cc** 注册账户并完成设备绑定

---

## 第一步：下载

前往 [Releases](https://github.com/daboluocc/bbclaw/releases) 页面下载，或使用以下固定链接（始终指向最新版）：

| 平台 | 一键下载 |
|------|----------|
| macOS (Apple Silicon) | `curl -L -o bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-darwin-arm64` |
| macOS (Intel) | `curl -L -o bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-darwin-amd64` |
| Linux (x86_64) | `curl -L -o bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-linux-amd64` |
| Linux (ARM64) | `curl -L -o bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-linux-arm64` |

下载后赋予执行权限：

```bash
chmod +x bbclaw-home-adapter
```

---

## 第二步：配置

创建 `.env.home` 配置文件：

```bash
# 运行模式：cloud = 公网中转
ADAPTER_MODE=cloud

# Cloud 连接
CLOUD_WS_URL=wss://bbclaw.daboluo.cc/ws
CLOUD_AUTH_TOKEN=你的cloud认证token

# 家庭站点标识（在 Cloud 注册时获得）
HOME_SITE_ID=your-home-site

# 本地 OpenClaw Gateway 地址
OPENCLAW_WS_URL=ws://127.0.0.1:18789
```

| 变量 | 说明 |
|------|------|
| `ADAPTER_MODE` | 必须设为 `cloud` |
| `CLOUD_WS_URL` | BBClaw Cloud 的 WebSocket 地址 |
| `CLOUD_AUTH_TOKEN` | 认证 token，在 bbclaw.daboluo.cc 注册后获取 |
| `HOME_SITE_ID` | 家庭站点 ID，用于 Cloud 路由；**可省略**，省略时 Adapter 会用本机稳定派生的 UUID（同一机器上保持不变） |
| `OPENCLAW_WS_URL` | 本地 OpenClaw Gateway 的 WebSocket 地址（默认常为 `ws://127.0.0.1:18789`） |

---

## 第三步：启动

在放置二进制与 `.env.home` 的目录执行（将文件名换成你的平台）：

```bash
set -a; source .env.home; set +a
./bbclaw-adapter-darwin-arm64
```

`ADAPTER_MODE` **必须**为 `cloud`；二进制不接受 `-c`，配置全靠环境变量。

看到类似以下日志即表示连接成功：

```
connected to cloud as home_adapter
home_site_id=your-home-site
waiting for device transcripts...
```

---

## 第四步：常驻运行

### macOS（launchd）

创建 `~/Library/LaunchAgents/com.bbclaw.home-adapter.plist`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.bbclaw.home-adapter</string>
    <key>ProgramArguments</key>
    <array>
        <string>/path/to/bbclaw-adapter-darwin-arm64</string>
    </array>
    <key>EnvironmentVariables</key>
    <dict>
        <key>ADAPTER_MODE</key>
        <string>cloud</string>
        <key>CLOUD_WS_URL</key>
        <string>wss://bbclaw.daboluo.cc/ws</string>
        <key>CLOUD_AUTH_TOKEN</key>
        <string>你的token</string>
        <key>HOME_SITE_ID</key>
        <string>your-home-site</string>
        <key>OPENCLAW_WS_URL</key>
        <string>ws://127.0.0.1:18789</string>
    </dict>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/tmp/bbclaw-home-adapter.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/bbclaw-home-adapter.err</string>
</dict>
</plist>
```

```bash
launchctl load ~/Library/LaunchAgents/com.bbclaw.home-adapter.plist
```

### Linux（systemd）

创建 `/etc/systemd/system/bbclaw-home-adapter.service`：

```ini
[Unit]
Description=BBClaw Home Adapter (Cloud)
After=network.target

[Service]
EnvironmentFile=/path/to/.env.home
ExecStart=/path/to/bbclaw-adapter-linux-amd64
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable bbclaw-home-adapter
sudo systemctl start bbclaw-home-adapter
```

---

## 验证

1. Home Adapter 日志显示已连接 Cloud
2. 在 **https://bbclaw.daboluo.cc** 的设备管理页面确认 Home Adapter 在线
3. 带 BBClaw 设备连接任意 WiFi，按 PTT 说话，确认能收到 AI 回复

---

## 常见问题

### Home Adapter 连不上 Cloud

- 检查 `CLOUD_WS_URL` 是否正确
- 检查 `CLOUD_AUTH_TOKEN` 是否与注册时一致
- 确认家中网络能访问 `bbclaw.daboluo.cc`

### 设备说话没有回复

- 确认 Home Adapter 日志中有收到 `voice.transcript`
- 确认本地 OpenClaw Gateway 正在运行且 `OPENCLAW_WS_URL` 可达
- 检查 OpenClaw 的 agent 配置是否正常

### 局域网模式与公网模式的区别

| | 局域网模式 | 公网模式 |
|---|---|---|
| 环境变量 | `ADAPTER_MODE=local`（默认） | `ADAPTER_MODE=cloud` |
| 连接方向 | 设备直连 Adapter | Adapter 主动连 Cloud |
| 音频处理 | Adapter 本地做 ASR | Cloud 做 ASR |
| 网络要求 | 同一 WiFi | 家中能上网即可 |
| 职责 | 音频流 + ASR + TTS + 显示 | 仅文本中转（transcript → OpenClaw → reply） |

---

## AI Prompt 一键部署

> 复制下方 Prompt 发给你的 AI 助手（ChatGPT / Claude / Kiro 等），替换占位符后执行，自动完成下载、配置和启动。

| 占位符 | 说明 | 获取方式 |
|--------|------|----------|
| `<你的token>` | Cloud 认证 token | 在 [bbclaw.daboluo.cc](https://bbclaw.daboluo.cc) 注册后获取 |
| `<你的家庭站点ID>` | Home Site ID | 注册后在设备管理页面查看 |
| `<你的OpenClaw地址>` | 本地 OpenClaw Gateway WS 地址 | 默认 `ws://127.0.0.1:18789` |

````
帮我在这台机器上部署 BBClaw 公网版 Home Adapter。请按以下步骤执行：

### 1. 检测系统并下载

自动检测当前系统架构，用对应的固定链接下载最新版到 ~/bbclaw/ 目录：

- macOS ARM: `curl -L -o ~/bbclaw/bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-darwin-arm64`
- macOS Intel: `curl -L -o ~/bbclaw/bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-darwin-amd64`
- Linux x86_64: `curl -L -o ~/bbclaw/bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-linux-amd64`
- Linux ARM64: `curl -L -o ~/bbclaw/bbclaw-home-adapter https://github.com/daboluocc/bbclaw/releases/latest/download/bbclaw-adapter-linux-arm64`

下载后赋予执行权限。

### 2. 创建配置文件

在 ~/bbclaw/ 下创建 .env.home：

```
ADAPTER_MODE=cloud
CLOUD_WS_URL=wss://bbclaw.daboluo.cc/ws
CLOUD_AUTH_TOKEN=<你的token>
HOME_SITE_ID=<你的家庭站点ID>
OPENCLAW_WS_URL=<你的OpenClaw地址，默认 ws://127.0.0.1:18789>
```

### 3. 启动测试

用 .env.home 中的环境变量启动 home-adapter，确认日志中出现 connected 字样。

### 4. 配置常驻运行

根据当前系统：
- macOS：创建 launchd plist，设置开机自启
- Linux：创建 systemd service，enable 并启动

### 5. 验证

确认进程在运行，输出最近几行日志。
````
