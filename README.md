

# ✈️ TG Session Generator

一个基于 Web 的 Telegram Session String 生成工具，支持二维码扫码和手机号登录。Docker 部署，开箱即用。

![Screenshot](https://youke2.picui.cn/s1/2025/12/12/693c3070663ca.png)

## ✨ 功能特点
- 📱 **Web 可视化界面**：操作简单，无需命令行。
- 🚀 **多种登录方式**：支持官方 App 扫码登录 (推荐) 和手机号验证码登录。
- 🐳 **Docker 部署**：轻量级，支持 x86 和 ARM (NAS/树莓派)。
- 🔒 **安全可靠**：数据仅保存在用户本地容器中，支持两步验证 (2FA)。
- 🛠 **自定义配置**：支持自定义 API ID/Hash 和 SOCKS5/HTTP 代理。

## 📥 快速开始 (Docker)

### 方法一：Docker CLI
```bash
docker run -d \
  --name tg-session \
  -p 8899:8899 \
  -v $(pwd)/sessions:/app/sessions \
  -e TG_LANG=zh \
  --restart unless-stopped \
  xudahua520/tg-session:latest
```
