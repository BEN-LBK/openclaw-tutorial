# 附录：命令参考

> OpenClaw CLI 完整命令列表

## 命令概览

```
openclaw
├── gateway      # Gateway 服务管理
├── init         # 初始化配置
├── config       # 配置管理
├── channels     # 通道管理
├── sessions     # 会话管理
├── agents       # Agent 管理
├── memory       # 记忆管理
├── cron         # 定时任务
├── logs         # 日志查看
├── status       # 状态查看
├── test         # 测试命令
└── diagnose     # 诊断报告
```

## Gateway 命令

### openclaw gateway start

启动 Gateway 服务。

```bash
# 基本启动
openclaw gateway start

# 指定端口
openclaw gateway start --port 8080

# 后台启动
openclaw gateway start --daemon

# 调试模式
openclaw gateway start --log-level debug
```

**选项：**

| 选项 | 说明 | 默认值 |
|------|------|--------|
| --port, -p | 监听端口 | 3456 |
| --host, -H | 监听地址 | localhost |
| --daemon, -d | 后台运行 | false |
| --log-level | 日志级别 | info |

### openclaw gateway stop

停止 Gateway 服务。

```bash
# 停止服务
openclaw gateway stop

# 强制停止
openclaw gateway stop --force
```

### openclaw gateway restart

重启 Gateway 服务。

```bash
# 重启服务
openclaw gateway restart

# 延迟重启（等待当前请求完成）
openclaw gateway restart --graceful
```

### openclaw gateway status

查看 Gateway 状态。

```bash
openclaw gateway status

# 输出示例：
# ✅ Gateway is running
# PID: 12345
# Uptime: 2 hours
# Memory: 256 MB
# Connections: 5
```

## 初始化命令

### openclaw init

初始化 OpenClaw 配置。

```bash
# 初始化
openclaw init

# 重置配置
openclaw init --reset

# 指定目录
openclaw init --dir /path/to/config
```

## 配置命令

### openclaw config get

获取配置值。

```bash
# 获取所有配置
openclaw config get

# 获取特定配置
openclaw config get gateway.port
openclaw config get agents.default.model
```

### openclaw config set

设置配置值。

```bash
# 设置配置
openclaw config set gateway.port 8080
openclaw config set agents.default.model gpt-4
```

### openclaw config validate

验证配置文件。

```bash
openclaw config validate

# 输出示例：
# ✅ Configuration is valid
```

## 通道命令

### openclaw channels status

查看通道状态。

```bash
# 所有通道
openclaw channels status

# 特定通道
openclaw channels status feishu
```

### openclaw channels test

测试通道连接。

```bash
# 测试飞书通道
openclaw channels test feishu

# 测试 Discord 通道
openclaw channels test discord --token "your-token"
```

## 会话命令

### openclaw sessions list

列出所有会话。

```bash
# 列出会话
openclaw sessions list

# 筛选活跃会话
openclaw sessions list --active --since 1h
```

**选项：**

| 选项 | 说明 |
|------|------|
| --active | 仅显示活跃会话 |
| --since | 时间范围（如 1h, 1d） |
| --limit | 限制数量 |

### openclaw sessions history

查看会话历史。

```bash
openclaw sessions history <session-id>

# 限制消息数
openclaw sessions history <session-id> --limit 50
```

### openclaw sessions send

向会话发送消息。

```bash
openclaw sessions send <session-id> "Hello, Agent!"
```

### openclaw sessions clear

清除会话数据。

```bash
# 清除所有会话
openclaw sessions clear

# 清除特定会话
openclaw sessions clear <session-id>
```

## Agent 命令

### openclaw agents list

列出所有 Agent。

```bash
openclaw agents list

# 输出示例：
# Name        Model           Status
# default     gpt-4           active
# creative    gpt-4           active
# paper       claude-3-opus   active
```

### openclaw agents create

创建新 Agent。

```bash
# 交互式创建
openclaw agents create

# 从模板创建
openclaw agents create --template creative --name my-agent
```

### openclaw agents test

测试 Agent。

```bash
openclaw agents test creative --message "写一个小红书文案"
```

## 记忆命令

### openclaw memory search

搜索记忆。

```bash
openclaw memory search "项目进度"

# 指定结果数量
openclaw memory search "项目" --limit 10
```

### openclaw memory add

添加记忆。

```bash
openclaw memory add "用户偏好中文回复"
```

### openclaw memory clear

清除记忆。

```bash
# 清除所有记忆
openclaw memory clear

# 清除特定日期前的记忆
openclaw memory clear --before 2026-01-01
```

## 定时任务命令

### openclaw cron list

列出定时任务。

```bash
openclaw cron list

# 输出示例：
# ID              Name           Schedule      Status
# daily-summary   每日总结        0 9 * * *     enabled
# weekly-report   每周报告        0 9 * * 1     enabled
```

### openclaw cron add

添加定时任务。

```bash
openclaw cron add \
  --name "daily-summary" \
  --schedule "0 9 * * *" \
  --message "生成昨日工作总结"
```

### openclaw cron run

手动触发任务。

```bash
openclaw cron run daily-summary
```

### openclaw cron remove

删除定时任务。

```bash
openclaw cron remove daily-summary
```

## 日志命令

### openclaw logs

查看日志。

```bash
# 实时日志
openclaw logs --follow

# 筛选级别
openclaw logs --level error

# 搜索关键词
openclaw logs --grep "timeout"

# 时间范围
openclaw logs --since "2h" --until "1h"

# 特定通道
openclaw logs --channel feishu
```

**选项：**

| 选项 | 说明 |
|------|------|
| --follow, -f | 实时跟踪 |
| --level | 日志级别 |
| --grep | 搜索关键词 |
| --since | 开始时间 |
| --until | 结束时间 |
| --channel | 通道筛选 |
| --limit | 行数限制 |

## 状态命令

### openclaw status

查看系统状态。

```bash
openclaw status

# 输出示例：
# 🦞 OpenClaw Status
# 
# Gateway: ✅ Running (PID: 12345)
# Uptime: 2 hours
# Memory: 256 MB / 1024 MB
# CPU: 15%
# 
# Channels:
#   feishu:   ✅ Connected
#   discord:  ✅ Connected
#   telegram: ⚠️ Webhook not set
# 
# Agents: 3 active
# Sessions: 5 active
```

## 测试命令

### openclaw test

测试各种组件。

```bash
# 测试模型
openclaw test model gpt-4

# 测试通道
openclaw test channel feishu

# 测试技能
openclaw test skill xiaohongshu-writing

# 测试记忆
openclaw test memory
```

## 诊断命令

### openclaw diagnose

生成诊断报告。

```bash
# 生成报告
openclaw diagnose

# 保存到文件
openclaw diagnose > diagnostic-report.txt

# 包含敏感信息（脱敏）
openclaw diagnose --include-secrets
```

## 技能命令 (clawhub)

### clawhub search

搜索技能。

```bash
clawhub search "writing"
clawhub search "image"
```

### clawhub install

安装技能。

```bash
clawhub install xiaohongshu-writing
clawhub install xiaohongshu-writing --version 1.2.0
```

### clawhub list

列出已安装技能。

```bash
clawhub list
```

### clawhub update

更新技能。

```bash
# 更新特定技能
clawhub update xiaohongshu-writing

# 更新所有
clawhub update --all
```

### clawhub uninstall

卸载技能。

```bash
clawhub uninstall xiaohongshu-writing
```

## MCP 命令 (mcporter)

### mcporter list

列出 MCP 服务器。

```bash
mcporter list
```

### mcporter call

调用 MCP 工具。

```bash
mcporter call github search_repos --query "openclaw"
```

## 全局选项

| 选项 | 说明 |
|------|------|
| --help, -h | 显示帮助 |
| --version, -v | 显示版本 |
| --config, -c | 指定配置文件 |
| --log-level | 设置日志级别 |
| --no-color | 禁用颜色输出 |
| --json | JSON 格式输出 |

## 环境变量

| 变量 | 说明 |
|------|------|
| OPENCLAW_CONFIG_DIR | 配置目录路径 |
| OPENCLAW_LOG_LEVEL | 日志级别 |
| OPENAI_API_KEY | OpenAI API Key |
| ANTHROPIC_API_KEY | Anthropic API Key |
| GOOGLE_API_KEY | Google API Key |
| BRAVE_API_KEY | Brave Search API Key |

---

_🦞 附录完 | 命令参考_
