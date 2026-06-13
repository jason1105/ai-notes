# Claude Code & Skills 入门实操手册

> 零基础 · 实操导向 · 联网核查（2026-05）  
> 信息来源：[code.claude.com/docs](https://code.claude.com/docs)

---

## 目录

**第一部分 · Claude Code**

1. [什么是 Claude Code](#1-什么是-claude-code)
2. [系统要求](#2-系统要求)
3. [安装](#3-安装)
4. [用 CC Switch 配置 API](#4-用-cc-switch-配置-api)
5. [第一次运行](#5-第一次运行)
6. [斜杠命令速查](#6-斜杠命令速查)
7. [实战工作流](#7-实战工作流)
8. [进阶技巧](#8-进阶技巧)

**第二部分 · Skills**

9. [什么是 Skills](#9-什么是-skills)
10. [Skills 的位置与加载规则](#10-skills-的位置与加载规则)
11. [创建第一个 Skill](#11-创建第一个-skill)
12. [Frontmatter 完整参考](#12-frontmatter-完整参考)
13. [进阶用法](#13-进阶用法)
14. [内置 Bundled Skills](#14-内置-bundled-skills)

---

# 第一部分 · Claude Code

## 1. 什么是 Claude Code

Claude Code 是 Anthropic 出品的**命令行 AI 编程工具**。它直接在你的终端里运行，能读写项目文件、执行 Shell 命令、修 bug、写测试、做重构——不是聊天框里的 AI，而是真正能"动手"的 AI 同事。

**一句话定位**：把 Claude 嵌进你的终端，像操作同事一样操作代码库。

> ⚠️ **注意**：Claude Code 需要付费账号（Pro、Max、Team、Enterprise 或 Console）。**免费的 Claude.ai 账号不包含 Claude Code 访问权限。**

---

## 2. 系统要求

| 项目 | 要求 |
|---|---|
| macOS | 13.0+ |
| Windows | 10 1809+ 或 Windows Server 2019+ |
| Linux | Ubuntu 20.04+ / Debian 10+ / Alpine 3.19+ |
| 硬件 | 4 GB+ RAM，x64 或 ARM64 处理器 |
| 网络 | 需要互联网连接 |
| Shell | Bash、Zsh、PowerShell 或 CMD |

---

## 3. 安装

### 方式一：原生安装（官方推荐）

**macOS / Linux / WSL：**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell：**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows CMD：**

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> ✅ 原生安装会**自动后台更新**，始终保持最新版本。

### 方式二：Homebrew（macOS）

```bash
brew install --cask claude-code        # 稳定版（约延迟一周）
brew install --cask claude-code@latest # 最新版
```

> ⚠️ Homebrew 不会自动更新，需手动运行 `brew upgrade claude-code`。

### 方式三：WinGet（Windows）

```powershell
winget install Anthropic.ClaudeCode
```

### 方式四：npm（高级用户）

```bash
npm install -g @anthropic-ai/claude-code
```

要求 Node.js ≥ 18。升级时用 `npm install -g @anthropic-ai/claude-code@latest`，**不要用** `npm update -g`。

> ⛔ **不要** 用 `sudo npm install -g`，会导致权限问题。

### 验证安装

```bash
claude --version

# 更全面的安装检查
claude doctor
```

---

## 4. 用 CC Switch 配置 API

[CC Switch](https://github.com/farion1231/cc-switch) 是一个开源跨平台桌面工具，专门用于管理 Claude Code（及 Codex、Gemini CLI 等）的 API 配置。它提供可视化界面，一键切换 Provider，告别手动编辑 JSON 文件。

> 如果你使用官方 claude.ai 账号，直接运行 `claude` 按浏览器提示登录即可，无需 CC Switch。
> CC Switch 主要面向使用 **第三方 API 代理**（如 OpenRouter、各类中转服务）或需要在**多个 Provider 之间快速切换**的用户。

### 安装 CC Switch

**macOS（推荐）：**
```bash
brew install --cask cc-switch
```

**Windows：** 从 [GitHub Releases](https://github.com/farion1231/cc-switch/releases) 下载 `.msi` 安装包，双击安装。

**Linux：**
```bash
# Ubuntu/Debian
sudo dpkg -i cc-switch.deb

# Fedora/RHEL
sudo rpm -i cc-switch.rpm

# Arch Linux
paru -S cc-switch-bin
```

### 添加 Provider

1. 打开 CC Switch，点击 **「Add Provider」**
2. 选择 **「Custom」**，填写配置：

```
名称：任意（如 OpenRouter、官方 API 等）
Base URL：API 服务地址（如 https://openrouter.ai/api/v1）
API Key：你的 Key（sk-xxxx）
```

3. 可选：配置模型映射（将 Claude Code 默认模型名映射到 Provider 支持的模型）：

```json
{
  "claude-sonnet-4-5": "anthropic/claude-sonnet-4-5",
  "claude-opus-4": "anthropic/claude-opus-4"
}
```

4. 点击 **「Save」** 保存

### 切换 Provider

在 Provider 列表中点击目标 Provider 的 **「Switch」** 按钮，CC Switch 会自动更新 `~/.claude/settings.json`。**切换后需要重启 Claude Code 才能生效。**

```bash
# 在 Claude Code 中退出再重启
/exit
claude
```

### 本地代理模式（v3.9.0+）

启用内置本地代理后，CC Switch 在本地起一个代理服务器，Claude Code 的所有请求经由它转发，支持：

- **自动故障转移**：主 Provider 不可用时自动切换到备用
- **请求日志**：记录所有 API 请求，方便排查问题
- **Token 用量统计**：跟踪每个 Provider 的消耗

```
请求路径：Claude Code → localhost:8080（CC Switch 代理）→ 实际 Provider → 模型
```

### 恢复官方登录

在 Provider 列表中切换到内置的 **「Official Login」** 预设，CC Switch 会自动还原官方配置；或手动执行：

```bash
rm ~/.claude/settings.json   # 删除自定义配置
claude                        # 重新走浏览器登录流程
```

### CC Switch 配置文件位置

| 数据类型 | 路径 |
|---|---|
| Provider / MCP / Skills | `~/.cc-switch/cc-switch.db`（SQLite） |
| 设备设置 | `~/.cc-switch/settings.json` |
| 自动备份 | `~/.cc-switch/backups/`（保留最近 10 份） |

### 常见坑与解决方案

> 以下问题来自 CC Switch GitHub Issues 及社区真实反馈（截至 2026-05）。

---

**坑 1：原生安装版 Claude Code 不读 `settings.json`，切换后 401 报错**

**现象**：CC Switch 切换 Provider 成功，但 `claude` 命令仍报 `401 authentication_error`。

**原因**：CC Switch 默认将配置写入 `~/.claude/settings.json`，但 **原生安装版（`curl | bash` 安装，v2.1.42+）只读环境变量**，完全忽略 `settings.json`。

**解决**：在 shell 配置里直接写死环境变量，或用 CC Switch 的"写入环境变量"功能（较新版本已支持）：

```bash
# 写入 ~/.zshrc 或 ~/.bashrc，优先级最高
export ANTHROPIC_BASE_URL="https://你的代理地址"
export ANTHROPIC_AUTH_TOKEN="sk-你的key"
source ~/.zshrc   # 立即生效
```

---

**坑 2：`ANTHROPIC_BASE_URL` 带了 `/v1` 后缀导致 404**

**现象**：连接报 404，路径显示为 `/v1/v1/messages`。

**原因**：Claude Code 会自动在 URL 后追加 `/v1/messages`，如果 Base URL 本身已包含 `/v1`，最终路径就会重复。

**正确写法**：

```bash
# ✅ 只写域名根路径
export ANTHROPIC_BASE_URL="https://api.example.com"

# ❌ 错误：加了 /v1，实际请求变成 /v1/v1/messages
export ANTHROPIC_BASE_URL="https://api.example.com/v1"
```

---

**坑 3：第三方 API 不支持 `/v1/messages` 原生协议**

**现象**：切换到某 Provider 后，请求报 404 或响应格式异常，功能（如 Tool Use、流式输出）表现不对。

**原因**：Claude Code 固定发送 Anthropic 原生协议（`POST /v1/messages`，带 `anthropic-version` 头），而部分代理只实现了 OpenAI 兼容协议（`/v1/chat/completions`）。两者不兼容。

**快速验证 Provider 是否支持原生协议**：

```bash
curl -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "x-api-key: $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-sonnet-4-5","max_tokens":10,"messages":[{"role":"user","content":"hi"}]}'
# 返回 200 且含 "type":"message" → 原生协议支持 ✅
# 返回 404 或含 "choices" → 仅支持 OpenAI 协议 ❌
```

---

**坑 4：切换 Provider 后 Claude Code 未更新，仍用旧配置**

**现象**：CC Switch 显示已切换，但 `claude` 仍调用旧 Provider。

**原因**：Claude Code 不会热重载配置，必须完整退出再重启。

**解决**：

```bash
# 在 Claude Code 会话里
/exit

# 重新启动
claude
```

另外，若 shell 里有通过 `export` 手动设置的环境变量，**它们的优先级高于 settings.json**，会盖过 CC Switch 的配置。检查方式：

```bash
env | grep -E 'ANTHROPIC|CLAUDE'
# 如有残留，unset 掉
unset ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN
```

---

**坑 5：切换 Provider 时 MCP 配置丢失**

**现象**：切换 Provider 后，之前在 `settings.json` 手动添加的 MCP Server 配置消失了。

**原因**：CC Switch 旧版本（v3.9 以前）切换时会整体覆盖 `settings.json`，导致非 Provider 字段（MCP、插件配置等）被清空。

**解决**：
- 升级 CC Switch 至最新版（已改为只替换 Provider 相关字段，保留其他配置）
- 或将 MCP 配置迁移到 CC Switch 的 MCP 管理界面统一管理，而不要手动写 `settings.json`

---

**坑 6：模型名称不匹配，报 "model not found" 或 "no access"**

**现象**：切换到第三方 Provider 后，Claude Code 启动提示 `There's an issue with the selected model`，或请求报 404/model_not_found。

**原因**：Claude Code 默认使用 `claude-sonnet-4-5` 等 Anthropic 模型 ID，但第三方 Provider 的模型名称可能不同（如 `anthropic/claude-sonnet-4-5`、`claude-3-5-sonnet-20241022` 等）。

**解决**：在 CC Switch 的 Provider 配置里添加**模型映射**，或通过环境变量指定：

```bash
# 直接指定模型 ID（以第三方 Provider 实际提供的为准）
export ANTHROPIC_MODEL="anthropic/claude-sonnet-4-5"
export ANTHROPIC_SMALL_FAST_MODEL="anthropic/claude-haiku-4-5"
```

在 CC Switch 里也可以直接编辑 Provider 的 Model Mapping 字段：
```json
{
  "claude-sonnet-4-5":       "anthropic/claude-sonnet-4-5",
  "claude-opus-4":           "anthropic/claude-opus-4",
  "claude-haiku-4-5":        "anthropic/claude-haiku-4-5"
}
```

---

**坑 7：macOS 首次运行被 Gatekeeper 拦截**

**现象**：双击 CC Switch 后弹出 "无法打开，因为它来自未验证的开发者"。

**解决**：
```
系统设置 → 隐私与安全性 → 在页面底部找到被拦截的 CC Switch → 点击「仍要打开」
```
或终端执行：
```bash
xattr -d com.apple.quarantine /Applications/CC\ Switch.app
```

---

**坑 8：Thinking（深度推理）功能在第三方 API 失效或报错**

**现象**：使用 `/effort high` 或在提示中写 `ultrathink` 后，第三方 Provider 返回格式错误或 thinking 内容为空。

**原因**：Thinking 功能依赖 Anthropic 原生协议中的 `thinking` 参数和特殊的 SSE 事件格式，很多第三方代理未完全实现。

**CC Switch 的缓解方案**：v3.10.0+ 内置了 **Claude Rectifier**，自动修复 thinking signature 格式，提升第三方兼容性。确认已开启：CC Switch 设置 → Claude Rectifier → 开启。

若仍有问题，换用支持原生协议的 Provider，或切回官方账号使用 thinking 相关功能。

---

## 5. 第一次运行

**1. 进入你的项目目录**

```bash
cd ~/myproject
```

**2. 启动 Claude Code**

```bash
claude
```

**3. 输入第一个任务**

```
# 了解项目结构
帮我梳理一下这个项目的结构，主要入口在哪里？

# 直接改代码
src/utils.js 第 42 行有个空指针，帮我修了

# 写新功能
给 user.service.ts 加一个 getUserByEmail 方法，要带错误处理
```

**4. 确认操作**

Claude 会在写文件或执行命令前展示它打算做什么，按 `y` 确认，`n` 拒绝。

---

## 6. 斜杠命令速查

在会话中输入 `/` 开头的命令控制 Claude Code 行为。

> 下方标有 **[Skill]** 的是内置 Bundled Skill（提示词驱动），其余是硬编码的内置命令。  
> 标有 `🔒 claude.ai` 的功能**依赖 Anthropic 云端基础设施**，使用第三方 API（CC Switch 切换的代理）时不可用，需要 claude.ai Pro/Max/Team/Enterprise 订阅账号。

### 常用基础命令

| 命令 | 用途 |
|---|---|
| `/help` | 显示帮助和所有命令 |
| `/clear [名称]` | 开启新会话，旧会话可用 `/resume` 恢复 |
| `/compact [说明]` | 压缩对话历史以释放上下文，可加压缩重点说明 |
| `/context [all]` | 可视化当前上下文占用情况 |
| `/status` | 查看版本、模型、账号和连接状态 |
| `/config` | 打开设置界面（主题、模型、输出风格等）|
| `/model [模型名]` | 切换模型，左右方向键调整 effort 等级 |
| `/effort [等级]` | 设置推理深度：`low` / `medium` / `high` / `xhigh` / `max` |
| `/exit` / `/quit` | 退出 |

### 任务与上下文管理

| 命令 | 用途 |
|---|---|
| `/plan [描述]` | 进入计划模式，先规划再执行 |
| `/goal [条件]` | 设置目标，Claude 持续执行直到条件满足 |
| `/btw <问题>` | 问一个不计入对话历史的临时问题 |
| `/rewind` | 回滚对话和代码到某个检查点 |
| `/resume [会话]` | 恢复之前的会话 |
| `/branch [名称]` | 在当前位置创建一个会话分支 |
| `/background [提示]` | 将当前会话转为后台 Agent 运行，解放终端 |
| `/tasks` | 查看和管理后台任务 |
| `/schedule [描述]` | 创建在 Anthropic 云端运行的定时任务 · `🔒 claude.ai` |
| `/remote-control` | 将本地 session 暴露给 claude.ai 远程控制 · `🔒 claude.ai` |
| `/teleport` | 把 Web 端的 session 拉到本地终端继续 · `🔒 claude.ai` |
| `/voice [模式]` | 语音输入 · `🔒 claude.ai` |

### 代码与 PR

| 命令 | 用途 |
|---|---|
| `/diff` | 交互式查看未提交改动和每轮变更的 diff |
| `/review [PR]` | 在本地对 PR 做代码审查 |
| `/security-review` | 分析当前分支改动的安全漏洞 |
| `/ultrareview [PR]` | 深度多代理 PR 审查，在 Anthropic 云端沙箱运行 · `🔒 claude.ai` |
| `/ultraplan <任务>` | 在 Anthropic 云端起草计划，浏览器审阅后执行 · `🔒 claude.ai` |
| `/autofix-pr [提示]` | 启动云端 session 自动修复 CI 失败和 Review 意见 · `🔒 claude.ai` |

### 内置 Bundled Skills

| 命令 | 用途 |
|---|---|
| `/simplify [重点]` | 审查并修复最近修改文件的代码质量和效率问题 |
| `/debug [描述]` | 开启 debug 日志，分析当前 session 问题 |
| `/batch <指令>` | 并行执行大规模代码库变更，每个单元独立 worktree |
| `/loop [间隔] [提示]` | 以固定间隔重复运行提示，适合监控任务 |
| `/run` | 启动并驱动你的应用，验证改动效果 |
| `/verify` | 构建并运行应用，确认代码变更正确性 |
| `/run-skill-generator` | 记录项目的构建和启动方式，供 `/run` `/verify` 使用 |
| `/fewer-permission-prompts` | 扫描历史记录，自动添加常用工具白名单，减少确认弹窗 |
| `/claude-api [migrate]` | 加载 Claude API 参考资料；`migrate` 子命令升级旧代码到新模型 |

### 项目配置

| 命令 | 用途 |
|---|---|
| `/init` | 为项目生成 `CLAUDE.md` 配置文件 |
| `/memory` | 编辑 `CLAUDE.md` 记忆文件 |
| `/permissions` | 管理工具使用的允许/询问/拒绝规则 |
| `/mcp` | 管理 MCP Server 连接 |
| `/hooks` | 查看 hook 配置 |
| `/doctor` | 诊断安装和配置问题 |
| `/skills` | 列出所有可用 Skill，按 `t` 按 token 排序 |
| `/radio` | 在浏览器打开 Claude FM 电台 · `🔒 claude.ai`（不支持 Bedrock/Vertex/Foundry）|

### 键盘快捷键

| 快捷键 | 作用 |
|---|---|
| `↑ / ↓` | 浏览历史输入 |
| `Ctrl + C` | 中断当前操作 |
| `Ctrl + L` | 清屏（不清上下文） |
| `Shift + Tab` | 切换 auto-accept 模式 |
| `Esc` | 取消当前输入 |

---

## 7. 实战工作流

### 🔧 修 Bug

```
# 描述报错，让 Claude 找原因并修复
TypeError: Cannot read properties of undefined (reading 'map')
在 src/components/UserList.tsx 第 28 行，帮我找原因并修复
```

### ✍️ 加新功能

```
在 services/order.service.ts 里加一个 cancelOrder 方法：
- 参数：orderId: string, reason: string
- 只有 status 为 'pending' 的订单才能取消
- 取消后调用已有的 EmailService.send 发邮件通知
- 用 TypeScript，加 JSDoc 注释
```

### 🔍 代码审查

```bash
# 先 diff，再让 Claude review
git diff HEAD~1 | claude -p "review 这些改动，指出潜在的安全问题和性能问题"

# 或者在会话中用命令
/review
/security-review
```

### 🧪 写测试

```
给 src/utils/validator.ts 里的 validateEmail 函数
写 Jest 单元测试，覆盖正常、边界、异常三类情况
```

### 🔄 大规模重构（并行）

```
# /batch 会把任务分解为 5-30 个独立单元，每个在单独 worktree 里并行执行
/batch 把 src/ 目录下所有 callback 风格的异步代码迁移为 async/await
```

### 📁 CLAUDE.md：给 Claude 的项目说明书

在项目根目录放 `CLAUDE.md`，Claude 每次启动都会读它：

```markdown
## 项目简介
电商后台管理系统，Java 17 + Spring Boot 3 + MySQL 8

## 编码规范
- 新代码使用 Java 17+ 语法
- Service 层必须写接口
- 禁止在 Controller 直接写业务逻辑
- 异常统一用 BusinessException 包装

## 常用命令
- 启动：mvn spring-boot:run
- 测试：mvn test
- 打包：mvn package -DskipTests

## 注意事项
- 数据库连接在 application-local.yml（不提交 git）
- UserMapper.xml 是自动生成的，不要手动修改
```

> 💡 用 `/init` 让 Claude 自动扫描项目生成初版 CLAUDE.md，再手动补充。

---

## 8. 进阶技巧

### 管道模式

```bash
# 把错误日志传给 Claude 分析
cat error.log | claude -p "分析这些错误，给出修复方案"

# 配合 git diff 做 review
git diff HEAD~1 | claude -p "review 这些改动，重点看安全性"
```

### 无交互模式（适合脚本集成）

```bash
# -p 参数直接执行，不进入交互会话
claude -p "帮我把所有 console.log 替换成 logger.info"

# 跳过所有确认（危险！操作前先提交 git）
claude --dangerously-skip-permissions -p "执行任务"
```

### 让 Claude 记住你的偏好

```
记住：我的项目用 pnpm 不用 npm，以后装包都用 pnpm
```

Claude 会把偏好存入 `~/.claude/CLAUDE.md`（全局记忆），之后所有项目都会遵守。

### MCP 扩展外部系统

通过 MCP（Model Context Protocol）接入 Slack、数据库、JIRA 等外部工具：

```bash
# 查看已连接的 MCP
/mcp

# 添加 MCP Server
claude mcp add my-server -- npx -y my-mcp-server
```

### 后台 Agent

```bash
# 把当前会话转为后台运行，解放终端
/background 继续完成这个重构任务

# 查看后台任务状态
claude agents
```

> `/background` 本身可与第三方 API 配合使用。但后续用 `/remote-control` 或 `/teleport` 从其他设备接入该 session，则 `🔒 claude.ai` 要求依然适用。

---

# 第二部分 · Skills

## 9. 什么是 Skills

Skills 是 Claude Code 里**可复用的任务执行方案**。

你把一套完整的工作流程写进一个 `SKILL.md` 文件，放到指定目录，之后：

- Claude 会根据对话内容**自动判断并加载**相关 Skill
- 你也可以输入 `/skill-name` **直接调用**

**类比**：CLAUDE.md 是"项目说明书"，Skills 是"标准作业流程（SOP）"。

> Skills 遵循 [Agent Skills 开放标准](https://agentskills.io)，可跨多种 AI 工具使用。

**一个小区别**：

- **旧版 `.claude/commands/`** 里的 `.md` 文件仍然有效（向后兼容）
- **新版 `.claude/skills/<名称>/SKILL.md`** 是推荐格式，支持更多功能

---

## 10. Skills 的位置与加载规则

### 存储位置

| 级别 | 路径 | 作用范围 |
|---|---|---|
| 个人 | `~/.claude/skills/<skill名>/SKILL.md` | 你的所有项目 |
| 项目 | `.claude/skills/<skill名>/SKILL.md` | 当前项目 |
| Plugin | `<plugin>/skills/<skill名>/SKILL.md` | 插件启用的范围 |
| 企业管理 | 见 managed settings | 组织内所有用户 |

同名 Skill 的优先级：企业 > 个人 > 项目。

### 自动发现规则

- Claude Code 监听 Skill 目录，**添加/修改/删除 SKILL.md 立即生效**，无需重启
- 从子目录启动时，也会加载父目录直到 repo 根的 Skill
- monorepo 支持：编辑 `packages/frontend/` 时，也会加载该目录下的 `.claude/skills/`

### Skill 目录结构

```
my-skill/
├── SKILL.md          # 主指令文件（必须）
├── reference.md      # 详细参考资料（按需加载）
├── examples/
│   └── sample.md     # 示例输出
└── scripts/
    └── helper.py     # 可执行脚本
```

> 💡 `SKILL.md` 尽量控制在 500 行以内，把大段参考资料放到独立文件，从 SKILL.md 里引用。

---

## 11. 创建第一个 Skill

### 示例：自动生成周报

**第一步：创建目录**

```bash
# 个人 Skill（所有项目可用）
mkdir -p ~/.claude/skills/weekly-report

# 或项目级 Skill（只在当前项目可用）
mkdir -p .claude/skills/weekly-report
```

**第二步：编写 SKILL.md**

```markdown
---
description: |
  生成团队周报。当用户说"写周报"、"生成周报"、
  "整理本周工作"时触发。
---

# 周报生成 Skill

## 目标
根据用户提供的工作记录，生成格式规范的团队周报。

## 执行步骤

1. 如果用户未提供本周完成事项，先询问
2. 如果用户未提供下周计划，先询问
3. 询问是否有风险或阻塞项
4. 按以下格式生成周报

## 输出格式

### 本周完成
- [事项]：[简要说明]

### 下周计划
- [计划]

### 风险 & 阻塞
- [如无填"无"]

## 注意事项
- 每条不超过 30 字，语言简洁
- 用第一人称（"我"/"我们"）
- 技术细节不展开，只写结果
```

**第三步：测试**

```bash
# 在项目目录启动 Claude Code
claude

# 方式一：自然语言触发（Claude 根据 description 自动加载）
帮我写本周周报

# 方式二：直接调用
/weekly-report
```

---

## 12. Frontmatter 完整参考

以下是 `SKILL.md` frontmatter 中可用的所有字段：

```yaml
---
name: my-skill                    # 显示名称，默认用目录名
description: |                    # 触发描述（推荐填写）
  什么情况下用这个 Skill，包含关键触发词。
  每个 Skill 的 description + when_to_use 合计上限 1536 字符。
when_to_use: |                    # 额外的触发说明（追加到 description）
  也可以在 XXX 情况下触发。
argument-hint: "[issue号] [分支名]"  # 自动补全时显示的参数提示
arguments: [issue, branch]         # 命名参数（按顺序映射到位置）
disable-model-invocation: true     # true = 只能你手动调用，Claude 不会自动触发
user-invocable: false              # false = 不在 / 菜单显示，只有 Claude 能加载
allowed-tools: Read Grep Bash(git *) # 该 Skill 激活时无需确认即可使用的工具
model: claude-opus-4-6             # 该 Skill 使用的模型（仅当次有效）
effort: high                       # 推理深度：low / medium / high / xhigh / max
context: fork                      # fork = 在独立子代理中运行
agent: Explore                     # 子代理类型：Explore / Plan / general-purpose
---
```

### 参数替换变量

| 变量 | 说明 |
|---|---|
| `$ARGUMENTS` | 调用时传入的全部参数 |
| `$ARGUMENTS[0]` / `$0` | 第一个参数 |
| `$ARGUMENTS[1]` / `$1` | 第二个参数（以此类推） |
| `$issue` | 用 `arguments` 声明的命名参数 |
| `${CLAUDE_SESSION_ID}` | 当前 session ID |
| `${CLAUDE_EFFORT}` | 当前 effort 等级 |
| `${CLAUDE_SKILL_DIR}` | 当前 Skill 所在目录路径 |

**示例**：

```yaml
---
name: fix-issue
description: 修复 GitHub issue
disable-model-invocation: true
---

按照编码规范修复 GitHub issue $ARGUMENTS。

1. 阅读 issue 描述
2. 理解需求
3. 实现修复
4. 补充测试
5. 提交 commit
```

调用 `/fix-issue 123` 时，`$ARGUMENTS` 替换为 `123`。

---

## 13. 进阶用法

### 动态注入运行时数据

用 `` !`命令` `` 语法，在 Skill 加载时执行 shell 命令，将输出嵌入提示：

```yaml
---
name: pr-summary
description: 总结当前 PR 的改动
context: fork
agent: Explore
---

## PR 信息
- diff 内容：!`gh pr diff`
- PR 评论：!`gh pr view --comments`
- 改动文件：!`gh pr diff --name-only`

## 任务
总结这个 PR 的改动要点，指出潜在风险。
```

> 这是**预处理**，不是 Claude 执行的命令。Claude 拿到的是命令输出的文本，不是命令本身。

多行命令用代码块：

````markdown
## 环境信息
```!
node --version
npm --version
git status --short
```
````

### 在子代理中运行（隔离执行）

加 `context: fork` 让 Skill 在独立上下文中运行，不访问你的对话历史：

```yaml
---
name: deep-research
description: 深入研究某个话题
context: fork
agent: Explore
---

研究 $ARGUMENTS：

1. 用 Glob 和 Grep 找相关文件
2. 阅读并分析代码
3. 总结发现，给出具体文件引用
```

### 控制调用权限

- `disable-model-invocation: true`：只有你能手动调用（用于 `/deploy`、`/commit` 等有副作用的操作）
- `user-invocable: false`：只有 Claude 能加载（用于背景知识型 Skill，不是可执行动作）

| 配置 | 你能调用 | Claude 能调用 |
|---|---|---|
| 默认 | ✅ | ✅ |
| `disable-model-invocation: true` | ✅ | ❌ |
| `user-invocable: false` | ❌ | ✅ |

---

## 14. 内置 Bundled Skills

Claude Code 内置了以下 Bundled Skills，开箱即用：

| 命令 | 功能 |
|---|---|
| `/simplify [重点]` | 并行启动三个审查 Agent，扫描最近修改的文件，修复代码复用、质量和效率问题 |
| `/debug [描述]` | 开启 debug 日志，分析 session 中的运行问题 |
| `/batch <指令>` | 将大型任务拆解为 5-30 个独立单元，在各自的 git worktree 中并行执行，每个单元独立提 PR |
| `/loop [间隔] [提示]` | 以固定间隔重复执行提示，适合监控任务。省略参数则 Claude 自主决定节奏 |
| `/run` | 启动并驱动你的应用，直接验证改动效果（需 v2.1.145+） |
| `/verify` | 构建并运行应用，确认代码变更正确性，不依赖测试（需 v2.1.145+） |
| `/run-skill-generator` | 记录项目构建和启动方式，供 `/run`、`/verify` 及其他 Agent 复用（需 v2.1.145+） |
| `/fewer-permission-prompts` | 扫描对话历史，自动将常用只读工具加入白名单，减少确认弹窗 |
| `/claude-api [migrate]` | 加载 Claude API 参考资料；`migrate` 子命令将旧代码升级到新模型版本 |

---

## 附录：常见问题

**Q: Skill 没有触发怎么办？**

1. 检查 `description` 里是否包含用户会说的关键词
2. 运行 `What skills are available?` 确认 Skill 已加载
3. 换一种说法，更贴近 description 里的描述
4. 直接用 `/skill-name` 手动调用

**Q: Skill 触发太频繁怎么办？**

把 description 写得更具体，或加 `disable-model-invocation: true`。

**Q: Skill 越用越多，上下文塞不下了？**

运行 `/doctor` 查看 Skill 预算是否溢出。可在 settings.json 里调大 `skillListingBudgetFraction`（默认 1% 的 context window），或用 `/skills` 把低优先级 Skill 设为 `name-only`。

**Q: 如何分发 Skill 给团队？**

- 提交 `.claude/skills/` 到 Git（所有人 clone 后自动可用）
- 打包为 Plugin（`.plugin` 文件）分发
- 企业用户：通过 managed settings 全组织推送

---

*最后更新：2026-05 · 基于 [code.claude.com/docs](https://code.claude.com/docs) 核查*
