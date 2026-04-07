# 公网版 Home Adapter 部署（AI Prompt 版）

> 复制下方 Prompt 发给你的 AI 助手（ChatGPT / Claude / Kiro 等），它会帮你自动完成下载、配置和启动。

---

## 使用方法

1. 复制下方代码块中的 Prompt
2. 把 `<你的token>` 等占位符替换成你的真实信息
3. 粘贴给 AI 助手执行

---

## Prompt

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

---

## 参数说明

| 占位符 | 说明 | 获取方式 |
|--------|------|----------|
| `<你的token>` | Cloud 认证 token | 在 [bbclaw.daboluo.cc](https://bbclaw.daboluo.cc) 注册后获取 |
| `<你的家庭站点ID>` | Home Site ID | 注册后在设备管理页面查看 |
| `<你的OpenClaw地址>` | 本地 OpenClaw Gateway WS 地址 | 默认 `ws://127.0.0.1:18789` |

---

完整手动部署步骤见 👉 [公网版 Home Adapter 部署](公网版-Home-Adapter-部署)
