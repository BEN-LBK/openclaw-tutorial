# 第四章：通道配置

> 让 Agent 接入各种消息平台

## 4.1 通道概述

通道（Channel）是 OpenClaw 与外部平台的**桥梁**，让用户可以通过熟悉的聊天工具与 Agent 交互。

```
[图表占位：通道连接图]

用户 ──► 飞书 ─┐
用户 ──► Discord ─┼──► OpenClaw Gateway ──► Agent
用户 ──► Telegram ─┤
用户 ──► Web ─────┘
```

## 4.2 支持的通道

| 通道 | 协议 | 认证方式 | 适用场景 |
|------|------|----------|----------|
| 飞书 | HTTP Webhook | App ID/Secret | 企业办公 |
| Discord | WebSocket | Bot Token | 社区运营 |
| Telegram | HTTP API | Bot Token | 国际用户 |
| WhatsApp | HTTP API | 手机号+Token | 即时通讯 |
| Signal | HTTP API | 号码+UUID | 隐私通讯 |
| Slack | HTTP Webhook | Bot Token | 团队协作 |
| Web Chat | WebSocket | 内置 | 快速体验 |

## 4.3 飞书通道配置

### 步骤 1：创建飞书应用

1. 访问 [飞书开放平台](https://open.feishu.cn)
2. 进入「开发者后台」→「创建企业自建应用」
3. 填写应用名称和描述
4. 记录以下信息：
   - **App ID**：cli_xxxxxxxxx
   - **App Secret**：xxxxxxxxxxxxxxxx

```
[图表占位：飞书应用创建截图占位]
```

### 步骤 2：配置权限

在「权限管理」中添加：

| 权限 | 说明 |
|------|------|
| contact:user.base:readonly | 获取用户基本信息 |
| im:message | 接收和发送消息 |
| im:message.group_at_msg | 群聊@消息 |
| im:message.p2p_msg | 单聊消息 |

### 步骤 3：配置事件订阅

1. 在「事件订阅」中启用：
   - 接收消息：`im.message.receive_v1`

2. 设置请求网址：
   ```
   https://your-domain.com/webhook/feishu
   ```

### 步骤 4：配置 openclaw.json

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxxxxxxxx",
      "appSecret": "xxxxxxxxxxxxxxxx",
      "encryptKey": "xxxxxxxxxxxxxxxx",
      "verificationToken": "xxxxxxxxxxxxxxxx",
      "events": {
        "message": true,
        "mention": true
      }
    }
  }
}
```

### 步骤 5：发布应用

1. 提交审核
2. 管理员审批
3. 发布到企业

## 4.4 Discord 通道配置

### 步骤 1：创建 Discord Bot

1. 访问 [Discord Developer Portal](https://discord.com/developers/applications)
2. 点击「New Application」创建应用
3. 进入「Bot」页面，点击「Add Bot」
4. 记录 **Bot Token**

### 步骤 2：配置 OAuth2

1. 进入「OAuth2」→「URL Generator」
2. 勾选权限：
   - bot
   - applications.commands
3. Bot 权限：
   - Send Messages
   - Read Message History
   - Mention Everyone
4. 复制生成的邀请链接，添加到服务器

### 步骤 3：配置 openclaw.json

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "botToken": "MTk4NjIyNDgzNDc...",
      "applicationId": "123456789012345678",
      "intents": [
        "Guilds",
        "GuildMessages",
        "DirectMessages"
      ]
    }
  }
}
```

## 4.5 Telegram 通道配置

### 步骤 1：创建 Bot

1. 在 Telegram 搜索 `@BotFather`
2. 发送 `/newbot`
3. 按提示设置 Bot 名称
4. 记录返回的 **Bot Token**

```
[图表占位：Telegram BotFather 对话截图占位]
```

### 步骤 2：配置 openclaw.json

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "1234567890:ABCdefGHIjklMNOpqrsTUVwxyz",
      "webhook": {
        "enabled": true,
        "url": "https://your-domain.com/webhook/telegram"
      }
    }
  }
}
```

## 4.6 Web Chat 配置

Web Chat 是内置通道，无需额外配置：

```json
{
  "channels": {
    "webchat": {
      "enabled": true,
      "port": 3456,
      "capabilities": {
        "inlineButtons": "all"
      }
    }
  }
}
```

访问地址：`http://localhost:3456/chat`

## 4.7 多通道配置示例

完整的多通道配置：

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx"
    },
    "discord": {
      "enabled": true,
      "botToken": "MTk4Nj..."
    },
    "telegram": {
      "enabled": true,
      "botToken": "123456:ABC..."
    },
    "webchat": {
      "enabled": true
    }
  }
}
```

## 4.8 通道优先级

当多个通道同时接收消息时：

```json
{
  "gateway": {
    "channelPriority": ["feishu", "discord", "telegram", "webchat"]
  }
}
```

## 4.9 安全配置

### Webhook 验证

```json
{
  "channels": {
    "feishu": {
      "verificationToken": "your-token",
      "encryptKey": "your-encrypt-key"
    }
  }
}
```

### IP 白名单

```json
{
  "gateway": {
    "ipWhitelist": [
      "101.132.122.0/24",
      "192.168.1.0/24"
    ]
  }
}
```

## 4.10 调试与测试

### 测试通道连接

```bash
# 检查通道状态
openclaw channels status

# 输出示例：
# ✅ feishu: Connected
# ✅ discord: Connected
# ⚠️ telegram: Webhook not set
# ✅ webchat: Running on port 3456
```

### 查看日志

```bash
# 实时日志
openclaw logs --channel feishu

# 输出示例：
# [2026-03-01 10:00:00] INFO  Received message from feishu
# [2026-03-01 10:00:01] INFO  Agent response sent
```

## 4.11 常见问题

### Q1：飞书消息无响应？

检查清单：
- ✅ 权限是否配置完整
- ✅ 事件订阅是否启用
- ✅ Webhook URL 是否可访问
- ✅ 应用是否已发布

### Q2：Discord Bot 不在线？

```bash
# 检查 Token 是否正确
openclaw test discord --token "your-token"

# 检查 intents 配置
openclaw config get channels.discord.intents
```

### Q3：Telegram Webhook 设置失败？

```bash
# 手动设置 Webhook
curl "https://api.telegram.org/bot<token>/setWebhook?url=<webhook-url>"
```

## 4.12 下一步

通道配置完成！接下来配置 AI 模型：

👉 **继续阅读**：[第五章：模型配置](./05-model-config.md)

---

_🦞 第四章完 | 预计操作时间：40 分钟_
