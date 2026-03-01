# 第二章：安装与初始化

> 5 分钟完成 OpenClaw 环境搭建

## 2.1 环境要求

### 系统要求

| 项目 | 最低要求 | 推荐配置 |
|------|----------|----------|
| 操作系统 | macOS / Linux / Windows (WSL) | macOS / Linux |
| Node.js | ≥ 18.0.0 | ≥ 20.0.0 |
| 内存 | 512 MB | 2 GB+ |
| 磁盘 | 100 MB | 1 GB+ |

### 检查环境

```bash
# 检查 Node.js 版本
node --version
# 输出示例：v20.10.0

# 检查 npm 版本
npm --version
# 输出示例：10.2.0
```

> ⚠️ **注意**：如果未安装 Node.js，请访问 https://nodejs.org 下载安装

## 2.2 安装 OpenClaw

### 方式一：npm 全局安装（推荐）

```bash
# 安装 OpenClaw
npm install -g openclaw

# 验证安装
openclaw --version
# 输出示例：1.0.0
```

### 方式二：从源码安装

```bash
# 克隆仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 安装依赖
npm install

# 构建项目
npm run build

# 链接到全局
npm link
```

## 2.3 初始化配置

### 运行初始化命令

```bash
# 初始化 OpenClaw
openclaw init

# 输出示例：
# ✅ 创建配置目录：~/.openclaw
# ✅ 生成配置文件：~/.openclaw/openclaw.json
# ✅ 创建默认 Agent：~/.openclaw/agents/default.md
# 🎉 初始化完成！
```

### 配置目录结构

初始化后，`~/.openclaw/` 目录结构如下：

```
[图表占位：目录结构树状图]

~/.openclaw/
├── openclaw.json           # 主配置文件 ⭐
├── agents/                 # Agent 配置
│   └── default.md          # 默认 Agent
├── skills/                 # 技能目录
│   └── (空)
├── memory/                 # 记忆存储
│   └── MEMORY.md           # 记忆索引
├── logs/                   # 日志文件
│   └── gateway.log
└── sessions/               # 会话数据
    └── (运行时生成)
```

## 2.4 配置文件详解

### openclaw.json 结构

```json
{
  "gateway": {
    "port": 3456,
    "host": "localhost"
  },
  "agents": {
    "default": {
      "model": "gpt-4",
      "systemPrompt": "agents/default.md"
    }
  },
  "channels": {},
  "memory": {
    "enabled": true,
    "type": "file"
  },
  "logging": {
    "level": "info"
  }
}
```

### 配置字段说明

| 字段 | 类型 | 说明 | 默认值 |
|------|------|------|--------|
| `gateway.port` | number | Gateway 端口 | 3456 |
| `gateway.host` | string | 监听地址 | localhost |
| `agents` | object | Agent 配置映射 | {} |
| `channels` | object | 通道配置映射 | {} |
| `memory.enabled` | boolean | 是否启用记忆 | true |
| `logging.level` | string | 日志级别 | info |

## 2.5 启动服务

### 启动 Gateway

```bash
# 前台启动（调试用）
openclaw gateway start

# 输出示例：
# 🚀 Gateway started at http://localhost:3456
# 📊 Dashboard: http://localhost:3456/dashboard
# 🔗 API: http://localhost:3456/api
```

### 后台运行

```bash
# 使用 PM2（推荐生产环境）
npm install -g pm2
pm2 start "openclaw gateway start" --name openclaw

# 查看状态
pm2 status openclaw

# 查看日志
pm2 logs openclaw
```

### 验证运行

```bash
# 检查服务状态
openclaw gateway status

# 输出示例：
# ✅ Gateway is running
# PID: 12345
# Uptime: 1 minute
# Memory: 150 MB
```

## 2.6 访问 Web 界面

启动后，打开浏览器访问：

- **Dashboard**：http://localhost:3456/dashboard
- **Web Chat**：http://localhost:3456/chat
- **API Docs**：http://localhost:3456/docs

```
[图表占位：Web 界面截图占位]
```

## 2.7 常见问题

### Q1：端口被占用怎么办？

```bash
# 查看端口占用
lsof -i :3456

# 修改端口（在 openclaw.json 中）
{
  "gateway": {
    "port": 8080  // 改为其他端口
  }
}
```

### Q2：npm 安装失败？

```bash
# 使用国内镜像
npm install -g openclaw --registry=https://registry.npmmirror.com

# 或设置全局镜像
npm config set registry https://registry.npmmirror.com
```

### Q3：macOS 提示权限问题？

```bash
# 给予执行权限
sudo chown -R $(whoami) ~/.openclaw
```

## 2.8 下一步

恭喜！你已经完成了 OpenClaw 的安装和初始化。

接下来，让我们配置你的第一个 Agent：

👉 **继续阅读**：[第三章：Agent 配置](./03-agent-config.md)

---

_🦞 第二章完 | 预计操作时间：20 分钟_
