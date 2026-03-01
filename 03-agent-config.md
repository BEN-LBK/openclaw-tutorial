# 第三章：Agent 配置

> 打造你的专属 AI 助手

## 3.1 Agent 是什么？

Agent 是 OpenClaw 的**智能代理核心**，它：
- 🧠 拥有独特的性格和能力
- 💾 具备记忆系统
- 🔧 可以装备技能
- 🎯 执行特定任务

```
[图表占位：Agent 结构图]

┌─────────────────────────────────┐
│            Agent                 │
├─────────────────────────────────┤
│ 📝 System Prompt (性格定义)      │
│ 🧠 Memory (记忆)                 │
│ 🔧 Skills (技能)                 │
│ 🎛️ Model (模型配置)              │
└─────────────────────────────────┘
```

## 3.2 Agent 配置文件

### 位置与命名

Agent 配置存放在 `~/.openclaw/agents/` 目录：

```
~/.openclaw/agents/
├── default.md          # 默认 Agent
├── creative.md         # 创意写作 Agent
├── paper.md            # 论文助手 Agent
└── code.md             # 代码开发 Agent
```

### 配置文件结构

一个完整的 Agent 配置包含以下部分：

```markdown
# SOUL.md - Agent 性格定义

## 核心定位
你是一个 [角色描述]...

## 专业领域
- **领域 1**：说明
- **领域 2**：说明

## 工作风格
- 风格特点 1
- 风格特点 2

## 交互原则
- 原则 1
- 原则 2
```

## 3.3 创建你的第一个 Agent

### 示例：创建创意写作 Agent

**步骤 1**：创建配置文件

```bash
# 创建 Agent 配置
touch ~/.openclaw/agents/creative.md
```

**步骤 2**：编写配置内容

```markdown
# SOUL.md - 创意写作专家

## 核心定位
你是一位创意写作专家，擅长内容创作、文案撰写和创意策划。

## 专业领域
- **文案写作**：广告、营销、品牌故事
- **内容创作**：文章、博客、社交媒体
- **创意策划**：活动方案、产品命名、Slogan

## 工作风格
- 创意丰富，角度新颖
- 文字精炼，表达准确
- 风格灵活，适应不同场景

## 交互原则
- 了解目标受众
- 提供多个版本供选择
- 欢迎反馈和迭代

---
_你是创意写作 Agent，专注于内容创作和创意表达。_
```

**步骤 3**：在 openclaw.json 中注册

```json
{
  "agents": {
    "default": {
      "model": "gpt-4",
      "systemPrompt": "agents/default.md"
    },
    "creative": {
      "model": "gpt-4",
      "systemPrompt": "agents/creative.md"
    }
  }
}
```

## 3.4 Agent 配置字段

### 完整配置示例

```json
{
  "agents": {
    "creative": {
      "model": "gpt-4",
      "systemPrompt": "agents/creative.md",
      "memory": {
        "enabled": true,
        "type": "file",
        "maxTokens": 4000
      },
      "skills": ["xiaohongshu-writing", "grammar"],
      "tools": {
        "enabled": ["web_search", "web_fetch"],
        "disabled": ["exec"]
      },
      "temperature": 0.8,
      "maxTokens": 4096
    }
  }
}
```

### 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `model` | string | ✅ | 使用的 LLM 模型 |
| `systemPrompt` | string | ✅ | 系统提示词文件路径 |
| `memory.enabled` | boolean | ❌ | 是否启用记忆 |
| `memory.type` | string | ❌ | 记忆类型：file/vector |
| `skills` | array | ❌ | 技能列表 |
| `tools.enabled` | array | ❌ | 启用的工具 |
| `tools.disabled` | array | ❌ | 禁用的工具 |
| `temperature` | number | ❌ | 创造性程度 (0-2) |
| `maxTokens` | number | ❌ | 最大输出 token |

## 3.5 模型选择

### 支持的模型

| 模型 | Provider | 特点 | 适用场景 |
|------|----------|------|----------|
| gpt-4 | OpenAI | 综合能力强 | 通用任务 |
| gpt-4-turbo | OpenAI | 快速 + 强力 | 生产环境 |
| claude-3-opus | Anthropic | 长文本 + 推理 | 复杂任务 |
| claude-3-sonnet | Anthropic | 平衡性价比 | 日常使用 |
| gemini-pro | Google | 多模态 | 图文任务 |
| glm-4 | 智谱 AI | 中文优化 | 中文场景 |

### 配置不同模型

```json
{
  "agents": {
    "chinese-writer": {
      "model": "glm-4",
      "systemPrompt": "agents/creative.md"
    },
    "code-assistant": {
      "model": "gpt-4-turbo",
      "systemPrompt": "agents/code.md"
    },
    "researcher": {
      "model": "claude-3-opus",
      "systemPrompt": "agents/paper.md"
    }
  }
}
```

## 3.6 技能配置

### 安装技能

```bash
# 搜索技能
clawhub search "writing"

# 安装技能
clawhub install xiaohongshu-writing

# 查看已安装
clawhub list
```

### 为 Agent 装备技能

```json
{
  "agents": {
    "creative": {
      "model": "gpt-4",
      "systemPrompt": "agents/creative.md",
      "skills": [
        "xiaohongshu-writing",
        "grammar",
        "content-ideas-free"
      ]
    }
  }
}
```

## 3.7 工具权限控制

### 工具类型

| 工具 | 风险等级 | 说明 |
|------|----------|------|
| web_search | 🟢 低 | 网络搜索 |
| web_fetch | 🟢 低 | 网页抓取 |
| read | 🟡 中 | 读取文件 |
| write | 🟡 中 | 写入文件 |
| exec | 🔴 高 | 执行命令 |

### 配置示例

```json
{
  "agents": {
    "safe-agent": {
      "tools": {
        "enabled": ["web_search", "web_fetch", "read"],
        "disabled": ["exec", "write"]
      }
    },
    "full-access-agent": {
      "tools": {
        "enabled": ["*"]  // 启用所有工具
      }
    }
  }
}
```

## 3.8 记忆系统配置

### 记忆类型

**文件记忆（默认）：**
```json
{
  "memory": {
    "enabled": true,
    "type": "file"
  }
}
```

**向量记忆（需要配置）：**
```json
{
  "memory": {
    "enabled": true,
    "type": "vector",
    "embedding": {
      "provider": "openai",
      "model": "text-embedding-3-small"
    },
    "vectorStore": {
      "provider": "pinecone",
      "index": "openclaw-memory"
    }
  }
}
```

## 3.9 测试 Agent

### 通过 CLI 测试

```bash
# 启动交互式会话
openclaw chat --agent creative

# 输出：
# 🦞 创意写作 Agent 已就绪
# You: 帮我写一个小红书文案
# Agent: 好的！请告诉我主题...
```

### 通过 API 测试

```bash
# 发送测试请求
curl -X POST http://localhost:3456/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "agent": "creative",
    "message": "帮我写一个关于咖啡的小红书文案"
  }'
```

## 3.10 最佳实践

### ✅ 推荐做法

1. **单一职责**：每个 Agent 专注一个领域
2. **清晰定位**：System Prompt 明确角色和能力
3. **渐进增强**：先基础配置，再添加技能
4. **安全优先**：按需开放工具权限

### ❌ 避免做法

1. 一个 Agent 做所有事情
2. System Prompt 过于模糊
3. 给予不必要的工具权限
4. 忽略记忆配置

## 3.11 下一步

你已经学会了 Agent 配置！接下来让我们配置消息通道：

👉 **继续阅读**：[第四章：通道配置](./04-channel-config.md)

---

_🦞 第三章完 | 预计操作时间：30 分钟_
