# 第六章：高级功能

> 解锁 OpenClaw 的进阶能力

## 6.1 本章概览

本章将介绍 OpenClaw 的进阶功能：

```
[图表占位：高级功能地图]

高级功能
├── 记忆系统
│   ├── 文件记忆
│   └── 向量记忆
├── 技能系统
│   ├── 安装技能
│   └── 创建技能
├── 工具调用
│   ├── 内置工具
│   └── MCP 协议
├── 定时任务
│   └── Cron Jobs
└── 子代理
    └── 任务委派
```

## 6.2 记忆系统进阶

### 文件记忆结构

```
~/.openclaw/workspace/
├── MEMORY.md           # 记忆索引
├── USER.md             # 用户信息
├── SOUL.md             # Agent 性格
└── memory/             # 详细记忆
    ├── projects.md     # 项目记录
    ├── materials.md    # 素材库
    └── lessons.md      # 经验教训
```

### MEMORY.md 模板

```markdown
# MEMORY.md - 记忆索引

> 保持精简，仅记录关键信息索引。

## 用户信息
- **Name:** 用户名
- **Role:** 角色
- **Timezone:** 时区

## 项目记录
→ 详见 `memory/projects.md`

## 素材库
→ 详见 `memory/materials.md`

## 最近工作记录
- 2026-03-01: 完成某任务

---
*最后更新: 2026-03-01*
```

### 向量记忆配置

```json
{
  "memory": {
    "type": "vector",
    "embedding": {
      "provider": "openai",
      "model": "text-embedding-3-small"
    },
    "vectorStore": {
      "provider": "pinecone",
      "index": "openclaw-memory",
      "namespace": "production"
    },
    "retrieval": {
      "topK": 5,
      "minScore": 0.7
    }
  }
}
```

### 记忆操作

```bash
# 搜索记忆
openclaw memory search "项目进度"

# 添加记忆
openclaw memory add "用户偏好使用中文"

# 清除记忆
openclaw memory clear --before "2026-01-01"
```

## 6.3 技能系统

### 安装技能

```bash
# 搜索技能
clawhub search "writing"

# 安装技能
clawhub install xiaohongshu-writing

# 查看已安装
clawhub list

# 更新技能
clawhub update xiaohongshu-writing

# 更新所有
clawhub update --all
```

### 技能配置

```json
{
  "agents": {
    "creative": {
      "skills": [
        "xiaohongshu-writing",
        "grammar",
        "content-ideas"
      ]
    }
  }
}
```

### 创建自定义技能

**技能目录结构：**

```
skills/
└── my-skill/
    ├── SKILL.md        # 技能说明
    ├── prompts/        # 提示词模板
    │   └── main.md
    └── scripts/        # 辅助脚本
        └── helper.sh
```

**SKILL.md 示例：**

```markdown
---
name: my-skill
description: 我的自定义技能
---

# My Skill

## 功能说明
这个技能可以帮助 Agent ...

## 使用方法
当用户需要 ... 时，使用此技能。

## 示例
用户：帮我做某事
Agent：[使用 my-skill 处理]
```

## 6.4 工具调用 (Tool Calling)

### 内置工具列表

| 工具 | 功能 | 风险等级 |
|------|------|----------|
| read | 读取文件 | 🟡 中 |
| write | 写入文件 | 🟡 中 |
| edit | 编辑文件 | 🟡 中 |
| exec | 执行命令 | 🔴 高 |
| web_search | 网络搜索 | 🟢 低 |
| web_fetch | 网页抓取 | 🟢 低 |
| browser | 浏览器自动化 | 🟡 中 |
| message | 发送消息 | 🟢 低 |

### 工具权限配置

```json
{
  "agents": {
    "safe-agent": {
      "tools": {
        "policy": "allowlist",
        "allowlist": ["read", "web_search", "web_fetch"]
      }
    },
    "power-agent": {
      "tools": {
        "policy": "all"
      }
    }
  }
}
```

### MCP (Model Context Protocol)

**配置 MCP 服务器：**

```json
{
  "mcp": {
    "servers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/files"]
      },
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": {
          "GITHUB_TOKEN": "${GITHUB_TOKEN}"
        }
      }
    }
  }
}
```

**使用 mcporter CLI：**

```bash
# 列出 MCP 服务器
mcporter list

# 调用 MCP 工具
mcporter call github search_repos --query "openclaw"
```

## 6.5 定时任务 (Cron Jobs)

### 创建定时任务

```bash
# 添加定时任务
openclaw cron add \
  --name "daily-summary" \
  --schedule "0 9 * * *" \
  --message "请生成昨日工作总结"
```

### Cron 配置

```json
{
  "cron": {
    "jobs": [
      {
        "id": "daily-summary",
        "name": "每日工作总结",
        "schedule": {
          "kind": "cron",
          "expr": "0 9 * * *",
          "tz": "Asia/Shanghai"
        },
        "payload": {
          "kind": "agentTurn",
          "message": "请生成昨日工作总结"
        },
        "delivery": {
          "mode": "announce",
          "channel": "feishu",
          "to": "oc_xxxx"
        }
      }
    ]
  }
}
```

### 管理 Cron Jobs

```bash
# 列出所有任务
openclaw cron list

# 手动触发任务
openclaw cron run daily-summary

# 禁用任务
openclaw cron update daily-summary --disabled

# 删除任务
openclaw cron remove daily-summary
```

## 6.6 子代理 (Subagents)

### 概念说明

```
[图表占位：子代理架构图]

Main Agent (协调者)
    │
    ├──► Creative Agent (文案创作)
    │       └── 完成后汇报
    │
    ├──► Paper Agent (论文写作)
    │       └── 完成后汇报
    │
    └──► Code Agent (代码开发)
            └── 完成后汇报
```

### 委派任务

```json
{
  "message": "请帮我写一篇小红书文章",
  "delegate": {
    "agent": "creative",
    "timeout": 300
  }
}
```

### 查看子代理状态

```bash
# 列出活跃子代理
openclaw subagents list

# 输出示例：
# ID         Agent     Status    Runtime
# sub_001    creative  running   2m 30s
# sub_002    paper     done      5m 12s
```

## 6.7 会话管理

### 会话类型

| 类型 | 说明 | 生命周期 |
|------|------|----------|
| main | 主会话 | 持久 |
| isolated | 隔离会话 | 任务完成即销毁 |
| subagent | 子代理会话 | 跟随子代理 |

### 会话操作

```bash
# 列出会话
openclaw sessions list

# 查看会话历史
openclaw sessions history <session-id>

# 发送消息到会话
openclaw sessions send <session-id> "Hello"
```

## 6.8 日志与监控

### 日志级别

```json
{
  "logging": {
    "level": "debug",
    "outputs": ["console", "file"],
    "file": {
      "path": "~/.openclaw/logs/gateway.log",
      "maxSize": "10MB",
      "maxFiles": 5
    }
  }
}
```

### 查看日志

```bash
# 实时日志
openclaw logs --follow

# 筛选日志
openclaw logs --level error --since "1h"

# 搜索日志
openclaw logs --grep "error"
```

## 6.9 性能优化

### 缓存配置

```json
{
  "cache": {
    "enabled": true,
    "ttl": 3600,
    "maxSize": "100MB"
  }
}
```

### 并发控制

```json
{
  "gateway": {
    "concurrency": {
      "maxRequests": 100,
      "maxRequestsPerIP": 10
    }
  }
}
```

## 6.10 下一步

高级功能配置完成！接下来学习多 Agent 协作：

👉 **继续阅读**：[第七章：多 Agent 协作](./07-multi-agent.md)

---

_🦞 第六章完 | 预计操作时间：60 分钟_
