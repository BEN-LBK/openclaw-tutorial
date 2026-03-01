# 第七章：多 Agent 协作

> 打造 AI 团队，协同作战

## 7.1 为什么需要多 Agent？

单一 Agent 的局限：
- 🎯 无法精通所有领域
- 🔄 难以并行处理任务
- 📊 复杂任务效率低

多 Agent 协作的优势：
- ✅ 专业分工，各司其职
- ✅ 并行处理，提升效率
- ✅ 互相补充，能力全面

```
[图表占位：单 Agent vs 多 Agent 对比]

单 Agent 模式：
用户 ──► Agent ──► 结果 (串行处理)

多 Agent 模式：
                ┌──► Creative Agent ──┐
用户 ──► Main ──┼──► Paper Agent   ──┼──► 汇总结果
                └──► Code Agent    ──┘
```

## 7.2 协作架构模式

### 模式一：主从架构 (Coordinator-Worker)

```
[图表占位：主从架构图]

     Main Agent (协调者)
          │
    ┌─────┼─────┐
    │     │     │
   ▼     ▼     ▼
Agent1 Agent2 Agent3
(执行者) (执行者) (执行者)
```

**适用场景：**
- 任务可以明确拆分
- 需要统一协调
- 结果需要汇总

### 模式二：流水线架构 (Pipeline)

```
[图表占位：流水线架构图]

Input ──► Agent1 ──► Agent2 ──► Agent3 ──► Output
          (收集)     (分析)     (输出)
```

**适用场景：**
- 有明确处理顺序
- 每步依赖前一步
- 需要逐步优化

### 模式三：对等架构 (Peer-to-Peer)

```
[图表占位：对等架构图]

     Agent A ◄──────► Agent B
         │              │
         │              │
         ▼              ▼
     Agent C ◄──────► Agent D
```

**适用场景：**
- 需要互相讨论
- 创意碰撞
- 需要多角度反馈

## 7.3 配置多 Agent 系统

### Agent 配置示例

```json
{
  "agents": {
    "main": {
      "model": "gpt-4-turbo",
      "systemPrompt": "agents/main.md",
      "role": "coordinator"
    },
    "creative": {
      "model": "gpt-4",
      "systemPrompt": "agents/creative.md",
      "role": "worker"
    },
    "paper": {
      "model": "claude-3-opus",
      "systemPrompt": "agents/paper.md",
      "role": "worker"
    },
    "code": {
      "model": "gpt-4-turbo",
      "systemPrompt": "agents/code.md",
      "role": "worker"
    }
  }
}
```

### Main Agent 配置

**agents/main.md：**

```markdown
# Main Agent - 协调者

## 角色定位
你是团队协调者，负责：
- 分析用户需求
- 分配任务给专业 Agent
- 汇总各 Agent 结果
- 确保任务完成质量

## 可用 Agent
- **creative**: 文案创作、内容策划
- **paper**: 论文写作、学术研究
- **code**: 代码开发、技术实现

## 工作流程
1. 接收用户需求
2. 判断需要哪些 Agent 协作
3. 分配任务并说明要求
4. 收集结果并整合
5. 返回最终成果

## 交接格式
分配任务时使用标准格式：
【任务描述】
【具体要求】
【预期输出】

---
_你是协调者，确保团队高效协作。_
```

### Workspace 配置

**AGENTS.md：**

```markdown
# AGENTS.md - 多 Agent 工作空间规范

## Agent 列表
| Agent | 专长 | 触发关键词 |
|-------|------|-----------|
| main | 协调 | 所有任务 |
| creative | 文案 | 写作、文案、内容 |
| paper | 论文 | 论文、学术、研究 |
| code | 代码 | 编程、开发、代码 |

## 任务路由规则
1. 单一领域任务 → 直接分配
2. 多领域任务 → 并行分配
3. 复杂任务 → 流水线处理

## 协作规范
- 任务完成后必须汇报
- 使用统一的交接格式
- 遇到问题及时反馈
```

## 7.4 任务委派

### 使用 sessions_spawn

```bash
# 通过 API 委派任务
curl -X POST http://localhost:3456/api/spawn \
  -H "Content-Type: application/json" \
  -d '{
    "agent": "creative",
    "task": "写一篇关于 AI 的小红书文章",
    "mode": "run",
    "timeout": 300
  }'
```

### 在对话中委派

Main Agent 会自动识别并委派：

```
用户：帮我写一篇小红书文章，主题是 AI 自主编程

Main Agent：收到！这个任务适合 creative agent。
正在委派...

[委派任务到 creative agent]

Creative Agent：正在创作...
[完成创作]

Main Agent：creative agent 已完成任务！
[返回结果给用户]
```

## 7.5 会话通信

### Session 间消息传递

```json
{
  "action": "sessions_send",
  "sessionKey": "agent:creative:feishu:direct:xxx",
  "message": "请完成以下任务：..."
}
```

### 广播消息

```json
{
  "action": "message",
  "action": "broadcast",
  "targets": ["creative", "paper", "code"],
  "message": "团队会议通知..."
}
```

## 7.6 协作示例

### 示例 1：内容创作流水线

**任务：** 创作一篇公众号文章

**流程：**
```
1. Main 接收需求
2. 委派 creative → 写初稿
3. 委派 paper → 补充数据/引用
4. Main 汇总 → 返回用户
```

**配置：**
```json
{
  "workflows": {
    "article-creation": {
      "steps": [
        {"agent": "creative", "action": "draft"},
        {"agent": "paper", "action": "enrich"},
        {"agent": "main", "action": "finalize"}
      ]
    }
  }
}
```

### 示例 2：并行处理

**任务：** 准备多平台内容

**流程：**
```
                    ┌──► creative ──► 小红书文案
用户 ──► Main ──────┼──► creative ──► 公众号文章
                    └──► creative ──► 微博内容
```

**Main Agent 处理：**
```
我将并行委派给 3 个 creative agent 实例：
- 实例 1：小红书风格
- 实例 2：公众号风格
- 实例 3：微博风格

[等待所有实例完成]

汇总 3 份内容，返回给您。
```

## 7.7 状态管理

### 查看子代理状态

```bash
# 列出所有子代理
openclaw subagents list

# 输出示例：
# ID          Agent     Status    Task              Runtime
# sub_abc123  creative  running   小红书文案          2m 30s
# sub_def456  paper     done      论文大纲           5m 12s
# sub_ghi789  code      error     -                 1m 05s
```

### 监控子代理

```bash
# 实时监控
openclaw subagents watch

# 查看特定子代理日志
openclaw subagents logs sub_abc123
```

### 干预子代理

```bash
# 向子代理发送指令
openclaw subagents steer sub_abc123 --message "请加快进度"

# 终止子代理
openclaw subagents kill sub_abc123
```

## 7.8 错误处理

### 超时处理

```json
{
  "spawn": {
    "timeout": 300,
    "onTimeout": "retry",
    "maxRetries": 2
  }
}
```

### 错误回调

```json
{
  "spawn": {
    "onError": {
      "action": "notify",
      "target": "main",
      "message": "子任务执行失败"
    }
  }
}
```

## 7.9 最佳实践

### ✅ 推荐做法

1. **明确分工**：每个 Agent 有清晰职责
2. **统一格式**：使用标准的任务交接格式
3. **设置超时**：避免任务无限等待
4. **监控状态**：定期检查子代理运行情况
5. **错误处理**：准备好失败后的应对方案

### ❌ 避免做法

1. Agent 职责重叠
2. 缺少协调机制
3. 无限递归委派
4. 忽略错误处理
5. 资源竞争

## 7.10 高级技巧

### 动态负载均衡

```json
{
  "scheduling": {
    "strategy": "least-busy",
    "agents": {
      "creative": {
        "maxConcurrent": 3,
        "queueSize": 10
      }
    }
  }
}
```

### 优先级队列

```json
{
  "queue": {
    "priorities": {
      "urgent": 10,
      "normal": 5,
      "low": 1
    }
  }
}
```

## 7.11 下一步

多 Agent 协作配置完成！遇到问题时：

👉 **继续阅读**：[第八章：故障排查](./08-troubleshooting.md)

---

_🦞 第七章完 | 预计操作时间：90 分钟_
