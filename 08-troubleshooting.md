# 第八章：故障排查

> 遇到问题？这里有你需要的答案

## 8.1 常见问题速查表

| 问题 | 可能原因 | 快速解决 |
|------|----------|----------|
| Gateway 启动失败 | 端口占用 | 更换端口 |
| 消息无响应 | 通道配置错误 | 检查 Token |
| AI 回复异常 | 模型配置问题 | 验证 API Key |
| 记忆不生效 | 权限问题 | 检查文件权限 |
| 技能加载失败 | 路径错误 | 重新安装技能 |

## 8.2 Gateway 问题

### Q1：端口被占用

**错误信息：**
```
Error: listen EADDRINUSE: address already in use :::3456
```

**解决方案：**

```bash
# 方法 1：查看并终止占用进程
lsof -i :3456
kill -9 <PID>

# 方法 2：更换端口
# 在 openclaw.json 中修改
{
  "gateway": {
    "port": 8080
  }
}

# 方法 3：使用环境变量
PORT=8080 openclaw gateway start
```

### Q2：启动后立即退出

**排查步骤：**

```bash
# 查看详细日志
openclaw gateway start --log-level debug

# 检查配置文件
openclaw config validate

# 查看错误日志
cat ~/.openclaw/logs/gateway.log | grep ERROR
```

### Q3：内存占用过高

**诊断：**

```bash
# 查看内存使用
openclaw status

# 输出示例：
# Memory: 512 MB / 1024 MB (50%)
```

**解决方案：**

```json
{
  "gateway": {
    "memory": {
      "maxHeapSize": "512MB",
      "gcInterval": 60000
    }
  }
}
```

## 8.3 通道问题

### Q4：飞书消息无响应

**排查清单：**

```bash
# 1. 检查通道状态
openclaw channels status feishu

# 2. 验证配置
openclaw config get channels.feishu

# 3. 测试连接
openclaw test feishu
```

**常见原因：**

| 原因 | 解决方案 |
|------|----------|
| App ID/Secret 错误 | 重新获取并更新配置 |
| 权限不足 | 在飞书开放平台添加权限 |
| Webhook 未配置 | 设置事件订阅 URL |
| 应用未发布 | 提交审核并发布 |
| IP 白名单 | 添加服务器 IP |

### Q5：Discord Bot 不在线

**检查步骤：**

```bash
# 1. 验证 Token
openclaw test discord --token "your-token"

# 2. 检查 Intents
openclaw config get channels.discord.intents

# 3. 查看日志
openclaw logs --channel discord
```

**解决方案：**

1. 确保 Bot Token 正确
2. 在 Discord Developer Portal 启用 Privileged Intents
3. 检查 Bot 是否被服务器封禁

### Q6：Telegram Webhook 设置失败

**错误信息：**
```
Failed to set webhook: 404 Not Found
```

**解决方案：**

```bash
# 手动设置 Webhook
curl "https://api.telegram.org/bot<TOKEN>/setWebhook?url=<WEBHOOK_URL>"

# 验证 Webhook
curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
```

**注意事项：**
- Webhook URL 必须是 HTTPS
- 服务器必须有有效的 SSL 证书
- 防火墙需开放 443 端口

## 8.4 模型问题

### Q7：API Key 无效

**错误信息：**
```
Error: Invalid API Key
```

**排查：**

```bash
# 测试 API Key
openclaw test model gpt-4 --api-key "sk-xxx"

# 检查环境变量
echo $OPENAI_API_KEY
```

**解决方案：**
1. 确认 API Key 未过期
2. 检查账户余额
3. 重新生成 API Key

### Q8：模型响应超时

**错误信息：**
```
Error: Request timeout after 30000ms
```

**解决方案：**

```json
{
  "models": {
    "timeout": {
      "request": 60000,
      "connect": 10000
    }
  }
}
```

### Q9：Token 超限

**错误信息：**
```
Error: This model's maximum context length is 8192 tokens
```

**解决方案：**

```json
{
  "agents": {
    "my-agent": {
      "modelParams": {
        "maxTokens": 2048
      },
      "memory": {
        "maxContextTokens": 6000
      }
    }
  }
}
```

## 8.5 记忆问题

### Q10：记忆不生效

**排查：**

```bash
# 检查记忆配置
openclaw config get memory

# 查看记忆文件
cat ~/.openclaw/workspace/MEMORY.md

# 测试记忆检索
openclaw memory search "test"
```

**解决方案：**

1. 检查文件权限：
```bash
chmod 644 ~/.openclaw/workspace/MEMORY.md
```

2. 验证记忆启用：
```json
{
  "memory": {
    "enabled": true
  }
}
```

### Q11：向量记忆错误

**错误信息：**
```
Error: Failed to connect to vector store
```

**解决方案：**

```bash
# 检查向量数据库连接
openclaw test vector-store

# 检查 Embedding API
openclaw test embedding
```

## 8.6 技能问题

### Q12：技能加载失败

**错误信息：**
```
Error: Failed to load skill: xiaohongshu-writing
```

**解决方案：**

```bash
# 重新安装技能
clawhub uninstall xiaohongshu-writing
clawhub install xiaohongshu-writing

# 检查技能路径
openclaw config get skills.path

# 验证技能配置
clawhub validate xiaohongshu-writing
```

### Q13：技能执行错误

**排查：**

```bash
# 查看技能日志
openclaw logs --skill xiaohongshu-writing

# 测试技能
openclaw test skill xiaohongshu-writing
```

## 8.7 性能问题

### Q14：响应缓慢

**诊断：**

```bash
# 查看性能指标
openclaw stats --performance

# 输出示例：
# Average Response Time: 2.5s
# Memory Usage: 75%
# CPU Usage: 30%
```

**优化方案：**

1. 启用缓存：
```json
{
  "cache": {
    "enabled": true,
    "ttl": 3600
  }
}
```

2. 减少记忆检索量：
```json
{
  "memory": {
    "retrieval": {
      "topK": 3
    }
  }
}
```

3. 使用更快的模型：
```json
{
  "agents": {
    "fast-agent": {
      "model": "gpt-3.5-turbo"
    }
  }
}
```

## 8.8 日志分析

### 查看日志

```bash
# 实时日志
openclaw logs --follow

# 筛选错误
openclaw logs --level error

# 搜索关键词
openclaw logs --grep "timeout"

# 时间范围
openclaw logs --since "2h"
```

### 日志级别

| 级别 | 说明 |
|------|------|
| debug | 详细调试信息 |
| info | 一般信息 |
| warn | 警告信息 |
| error | 错误信息 |

### 调整日志级别

```json
{
  "logging": {
    "level": "debug"
  }
}
```

## 8.9 重置与恢复

### 重置配置

```bash
# 备份当前配置
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup

# 重置为默认配置
openclaw init --reset
```

### 清除缓存

```bash
# 清除所有缓存
openclaw cache clear

# 清除会话数据
openclaw sessions clear
```

### 完全重装

```bash
# 停止服务
openclaw gateway stop

# 删除配置目录
rm -rf ~/.openclaw

# 重新初始化
openclaw init
```

## 8.10 获取帮助

### 命令行帮助

```bash
# 查看帮助
openclaw --help
openclaw gateway --help
openclaw config --help
```

### 在线资源

| 资源 | 链接 |
|------|------|
| 官方文档 | https://docs.openclaw.ai |
| GitHub Issues | https://github.com/openclaw/openclaw/issues |
| Discord 社区 | https://discord.com/invite/clawd |
| 技能市场 | https://clawhub.com |

### 提交 Bug 报告

请包含以下信息：

```bash
# 生成诊断报告
openclaw diagnose > diagnostic-report.txt
```

报告内容：
- OpenClaw 版本
- 操作系统版本
- Node.js 版本
- 错误日志
- 配置文件（脱敏后）

---

_🦞 第八章完 | 随时查阅_
