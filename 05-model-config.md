# 第五章：模型配置

> 为 Agent 选择合适的大脑

## 5.1 模型概述

OpenClaw 支持多种大语言模型（LLM），你可以：
- 为不同 Agent 配置不同模型
- 灵活切换模型提供商
- 配置本地部署模型

```
[图表占位：模型选择决策树]

任务类型？
├─ 中文内容 → GLM-4 / Qwen
├─ 代码开发 → GPT-4 / Claude
├─ 长文本处理 → Claude 3
├─ 图文理解 → Gemini Pro Vision
└─ 通用场景 → GPT-4 Turbo
```

## 5.2 支持的模型提供商

| 提供商 | 模型 | 特点 | 定价 |
|--------|------|------|------|
| OpenAI | GPT-4, GPT-4-Turbo, GPT-3.5 | 综合能力强 | $$ |
| Anthropic | Claude 3 (Opus/Sonnet/Haiku) | 长上下文 | $$ |
| Google | Gemini Pro, Gemini Ultra | 多模态 | $ |
| 智谱 AI | GLM-4, GLM-3-Turbo | 中文优化 | ¥ |
| 阿里 | Qwen-Turbo, Qwen-Plus | 中文优化 | ¥ |
| 本地 | Llama 3, Mistral | 隐私安全 | 免费 |

## 5.3 OpenAI 配置

### 获取 API Key

1. 访问 [OpenAI Platform](https://platform.openai.com)
2. 进入「API Keys」页面
3. 点击「Create new secret key」
4. 记录生成的 Key（只显示一次）

### 配置 openclaw.json

```json
{
  "models": {
    "openai": {
      "provider": "openai",
      "apiKey": "sk-proj-xxxxxxxxxxxxxxxx",
      "baseUrl": "https://api.openai.com/v1",
      "models": {
        "gpt-4": {
          "contextWindow": 8192,
          "maxOutput": 4096
        },
        "gpt-4-turbo": {
          "contextWindow": 128000,
          "maxOutput": 4096
        }
      }
    }
  }
}
```

### 使用环境变量（推荐）

```bash
# 设置环境变量
export OPENAI_API_KEY="sk-proj-xxxxxxxxxxxxxxxx"
```

```json
{
  "models": {
    "openai": {
      "provider": "openai",
      "apiKey": "${OPENAI_API_KEY}"
    }
  }
}
```

## 5.4 Anthropic (Claude) 配置

### 获取 API Key

1. 访问 [Anthropic Console](https://console.anthropic.com)
2. 进入「API Keys」页面
3. 创建新的 API Key

### 配置 openclaw.json

```json
{
  "models": {
    "anthropic": {
      "provider": "anthropic",
      "apiKey": "sk-ant-xxxxxxxxxxxxxxxx",
      "models": {
        "claude-3-opus": {
          "contextWindow": 200000,
          "maxOutput": 4096
        },
        "claude-3-sonnet": {
          "contextWindow": 200000,
          "maxOutput": 4096
        },
        "claude-3-haiku": {
          "contextWindow": 200000,
          "maxOutput": 4096
        }
      }
    }
  }
}
```

## 5.5 Google Gemini 配置

### 获取 API Key

1. 访问 [Google AI Studio](https://makersuite.google.com/app/apikey)
2. 点击「Create API Key」
3. 复制生成的 Key

### 配置 openclaw.json

```json
{
  "models": {
    "google": {
      "provider": "google",
      "apiKey": "AIzaSyxxxxxxxxxxxxxxxx",
      "models": {
        "gemini-pro": {
          "contextWindow": 32000,
          "maxOutput": 2048
        },
        "gemini-pro-vision": {
          "contextWindow": 16000,
          "maxOutput": 2048,
          "multimodal": true
        }
      }
    }
  }
}
```

## 5.6 国内模型配置

### 智谱 AI (GLM)

```json
{
  "models": {
    "zhipu": {
      "provider": "zhipu",
      "apiKey": "xxxxxxxxxxxxxxxx.xxxxxxxxxxxxxxxx",
      "models": {
        "glm-4": {
          "contextWindow": 128000,
          "maxOutput": 4096
        },
        "glm-3-turbo": {
          "contextWindow": 32000,
          "maxOutput": 2048
        }
      }
    }
  }
}
```

### 阿里云通义千问 (Qwen)

```json
{
  "models": {
    "qwen": {
      "provider": "qwen",
      "apiKey": "sk-xxxxxxxxxxxxxxxx",
      "models": {
        "qwen-turbo": {
          "contextWindow": 8000,
          "maxOutput": 2000
        },
        "qwen-plus": {
          "contextWindow": 32000,
          "maxOutput": 2000
        },
        "qwen-max": {
          "contextWindow": 8000,
          "maxOutput": 2000
        }
      }
    }
  }
}
```

## 5.7 本地模型配置

### Ollama 集成

```bash
# 安装 Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 下载模型
ollama pull llama3
ollama pull mistral
```

### 配置 openclaw.json

```json
{
  "models": {
    "ollama": {
      "provider": "ollama",
      "baseUrl": "http://localhost:11434",
      "models": {
        "llama3": {
          "contextWindow": 8192,
          "maxOutput": 2048
        },
        "mistral": {
          "contextWindow": 8192,
          "maxOutput": 2048
        }
      }
    }
  }
}
```

## 5.8 为 Agent 指定模型

### 方式一：直接指定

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

### 方式二：使用模型别名

```json
{
  "models": {
    "aliases": {
      "fast": "gpt-3.5-turbo",
      "smart": "gpt-4-turbo",
      "chinese": "glm-4"
    }
  },
  "agents": {
    "quick-bot": {
      "model": "fast"
    },
    "smart-bot": {
      "model": "smart"
    }
  }
}
```

## 5.9 模型参数配置

### 常用参数

```json
{
  "agents": {
    "creative": {
      "model": "gpt-4",
      "modelParams": {
        "temperature": 0.8,      // 创造性 (0-2)
        "topP": 0.9,            // 多样性
        "maxTokens": 4096,      // 最大输出
        "presencePenalty": 0.6, // 话题新鲜度
        "frequencyPenalty": 0.5 // 用词多样性
      }
    },
    "precise": {
      "model": "gpt-4",
      "modelParams": {
        "temperature": 0.2,
        "topP": 0.95,
        "maxTokens": 2048
      }
    }
  }
}
```

### 参数说明

| 参数 | 范围 | 说明 | 推荐值 |
|------|------|------|--------|
| temperature | 0-2 | 创造性程度 | 创意 0.8 / 精确 0.2 |
| topP | 0-1 | 核采样 | 0.9 |
| maxTokens | - | 最大输出长度 | 按需 |
| presencePenalty | -2~2 | 新话题倾向 | 0.6 |
| frequencyPenalty | -2~2 | 用词多样性 | 0.5 |

## 5.10 模型回退配置

当主模型不可用时，自动切换备用模型：

```json
{
  "models": {
    "fallback": {
      "enabled": true,
      "chain": ["gpt-4-turbo", "gpt-4", "gpt-3.5-turbo"]
    }
  }
}
```

## 5.11 成本控制

### 设置预算限制

```json
{
  "models": {
    "budget": {
      "dailyLimit": 10.00,     // 每日限额（美元）
      "monthlyLimit": 200.00,  // 每月限额
      "alertThreshold": 0.8    // 80% 时警告
    }
  }
}
```

### 查看使用统计

```bash
# 查看今日用量
openclaw stats --today

# 输出示例：
# 今日调用量：1,234 次
# Token 消耗：123,456
# 预估费用：$2.34
```

## 5.12 测试模型

```bash
# 测试模型连接
openclaw test model gpt-4

# 输出示例：
# ✅ Model: gpt-4
# ✅ Provider: OpenAI
# ✅ Response: Hello! How can I help you today?
# ⏱️ Latency: 1.2s
```

## 5.13 下一步

模型配置完成！接下来探索高级功能：

👉 **继续阅读**：[第六章：高级功能](./06-advanced-features.md)

---

_🦞 第五章完 | 预计操作时间：30 分钟_
