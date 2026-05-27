# 实战任务 1.1: 验证 Claude Code 环境

## 目标
确认 Claude Code 已安装并可正常使用。

## 前置条件
如果你的环境还没有 Claude Code，需要先安装并配置认证。以下提供两种方式：

**安装方式（任选其一）：**

官方安装脚本（macOS / Linux）：
```bash
curl -fsSL https://claude.ai/install.sh | bash
```
Windows (PowerShell)：
```powershell
irm https://claude.ai/install.ps1 | iex
```
npm 全局安装（适合 Docker / 已有 Node 的环境）：
```bash
npm install -g @anthropic-ai/claude-code
```

**认证方式（任选其一）：**

方式一：浏览器登录（推荐，需 Anthropic 付费订阅）：
```bash
claude auth login
```

方式二：API Key 环境变量（适合企业代理或第三方 API）：
```bash
export ANTHROPIC_AUTH_TOKEN=你的API密钥
export ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic
export ANTHROPIC_MODEL=glm-4-flash
```

> 本课程学习环境已预装 Claude Code 并配置好认证，可直接进行下方操作。

## 操作
验证安装：
```bash
claude --version
```

验证模型响应：
```bash
claude -p "hello world" --output-format text
```

## 完成标准
`claude --version` 输出版本号，`claude -p "hello world"` 正常返回文本回复。
# 实战任务 1.2: 第一次对话

## 目标
在项目目录中启动 Claude Code 并完成第一次对话。

## 操作
进入一个代码项目目录（没有的话先创建空文件夹）：
```bash
mkdir -p ~/my-first-claude && cd ~/my-first-claude
```

启动 Claude Code：
```bash
claude
```

输入你的第一个请求：
```
请解释这个项目的目录结构，不要修改任何文件。
```

## 完成标准
Claude 读取项目文件并给出分析。你观察到它是在项目内部理解代码，而不是从零开始让你描述。
# 实战任务 1.3: 发现 slash 命令

## 目标
了解 Claude Code 内置的 slash 命令列表。

## 操作
在 Claude Code 提示符中输入：
```
/
```

你会看到一个命令菜单。尝试输入几个字母过滤，例如输入 `/co` 查看以 co 开头的命令。

## 完成标准
看到命令列表菜单，理解 slash 命令是 Claude Code 的内部操作入口，不是系统终端命令。
# 实战任务 1.4: 用 /compact 压缩上下文

## 目标
体验上下文压缩功能，理解长对话的管理方式。

## 操作
先和 Claude 进行一段较长的对话（可以多问几个问题，让它读多个文件）。

然后输入：
```
/compact
```

也可以带指令控制压缩保留的内容：
```
/compact 保留项目结构分析的结论
```

## 完成标准
看到上下文被压缩的提示。理解 /compact 是在长对话中保持效率的关键命令。
# 实战任务 1.5: 用 /init 生成 CLAUDE.md

## 目标
为项目生成 CLAUDE.md 配置文件。

## 操作
在 Claude Code 提示符中输入：
```
/init
```

Claude 会扫描你的项目，生成一份 CLAUDE.md 草稿。

## 完成标准
项目根目录生成了 CLAUDE.md 文件。打开查看内容，它应该包含项目的技术栈、常用命令和基本约定。
# 实战任务 1.6: 查看 /memory

## 目标
了解 Claude Code 的记忆管理入口。

## 操作
在 Claude Code 提示符中输入：
```
/memory
```

## 完成标准
看到记忆文件列表。理解记忆文件分为项目级（CLAUDE.md）和用户级，可以在编辑器中打开查看和编辑。
# 实战任务 1.7: 让 Claude 记住规则

## 目标
体验 Claude Code 的自动记忆功能。

## 操作
在 Claude Code 提示符中输入：
```
记住：这个项目使用 pnpm 而不是 npm
```

然后可以用 `/memory` 查看是否写入了记忆文件。

## 完成标准
确认 Claude 将规则写入了记忆文件。理解你可以通过自然语言让 Claude 记住项目规则，不需要手动编辑配置。
