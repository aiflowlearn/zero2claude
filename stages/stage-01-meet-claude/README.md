# 入门指南

## 什么是 Claude Code？

Claude Code 是一个运行在你的**终端**中的 **AI 编程助手**——终端就是开发者输入命令的那个文字窗口。你不需要在应用里点按钮，而是用自然语言输入你想做的事，Claude 会读取你的代码、建议修复方案、编写新功能、运行测试，甚至管理文件——这一切都是通过直接理解你机器上的项目来完成的。

**终端新手？**——关键术语解释：
* **Terminal**（也叫 console 或 command line）：一个用文字输入命令而不是点击图标的窗口。macOS 上叫 Terminal.app，Windows 上叫 Windows Terminal 或 PowerShell。
* **CLI**（Command Line Interface，命令行界面）：通过输入命令而非图形界面来控制的程序。Claude Code 就是一个 CLI 工具。
* **Slash command**（斜杠命令）：以 `/` 开头的快捷命令（如 `/help` 或 `/config`），触发 Claude Code 中的特定操作。
* **OAuth**：一种安全的登录方式，会打开浏览器让你登录，而不需要在终端里粘贴密码。
* **API key**（API 密钥）：让程序与服务进行身份验证的密钥。在连接 Claude Code 时作为 OAuth 的替代方案使用。
* **IDE**（Integrated Development Environment，集成开发环境）：带有内置工具的代码编辑器——VS Code、IntelliJ IDEA 和 PyCharm 都是常见的例子。

在使用任何 slash command 或构建工作流之前，你需要先在机器上运行 Claude Code。本模块将带你完成安装、身份验证、选择合适的终端和 IDE 设置，以及运行你的第一次会话。

## 前置条件

Claude Code 可在 macOS 13+、Ubuntu 20.04+（及其他现代 Linux 发行版）和 Windows 10 1809+（原生或 WSL）上运行。至少需要 4 GB 内存——推荐 8 GB 以获得流畅体验。始终需要活跃的网络连接。

你还需要付费的 Anthropic 订阅。Claude Code 支持 Claude Pro、Max、Team、Enterprise 和 Console 账户。免费的 Claude.ai 计划不包含 Claude Code 访问权限。或者，你可以使用来自 Anthropic Console 的 API key，或通过 Amazon Bedrock、Google Vertex AI 或 Microsoft Foundry 连接。

在 Windows 上，推荐安装 Git for Windows，这样 Claude Code 可以使用 Bash 工具。如果没有安装 Git for Windows，Claude Code 会改用 PowerShell 作为 shell 工具。

## 安装 CLI

推荐通过原生安装器安装 Claude Code。它会在后台自动更新，确保你始终使用最新版本。

在 macOS 或 Linux（包括 WSL）上：
```
curl -fsSL https://claude.ai/install.sh | bash
```

在 Windows 上通过 PowerShell：
```
irm https://claude.ai/install.ps1 | iex
```

也可以通过 npm 全局安装：
```
npm install -g @anthropic-ai/claude-code
```

安装完成后，验证是否成功：
```
claude --version
```

你可以通过 `/config` 控制更新通道——在 `latest`（最新功能）和 `stable`（经过测试的版本）之间选择。

## 身份验证

首次运行 `claude` 时，它会自动打开浏览器进行 OAuth 身份验证。使用你的 Anthropic 账户登录即可开始使用。

如果你使用 API key，请在启动前设置环境变量：
```
export ANTHROPIC_API_KEY=sk-ant-...
claude
```

本课程提供了一个默认的认证配置，你可以直接使用：
```
export ANTHROPIC_AUTH_TOKEN=594a95cf13c24818b4b0d8eac1effaba.D2MyrPvBTUZL0ZeH
export ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic
claude
```

对于企业或云服务商配置，使用对应的环境变量：
* **Amazon Bedrock**：`CLAUDE_CODE_USE_BEDROCK=1`
* **Google Vertex AI**：`CLAUDE_CODE_USE_VERTEX=1`
* **Microsoft Foundry**：`CLAUDE_CODE_USE_FOUNDRY=1`

你的凭证会被安全存储——在 Mac 上存储在 macOS Keychain 中，在 Linux 和 Windows 上存储在 `~/.claude/.credentials.json`（权限模式 0600）中。

要随时切换账户或重新认证，使用 `/logout`。你也可以通过 `claude auth login` 显式触发认证。

## IDE 扩展

Claude Code 最初是一个 CLI 工具，但现在已经有了主流编辑器的官方扩展。你可以同时使用两者——CLI 用于繁重的终端工作，扩展用于编辑器内的便捷操作。

**VS Code** 是最成熟的集成。从 VS Code Marketplace 安装，或运行 `code --install-extension Anthropic.claude-code`。它提供原生图形界面、可视化 diff 审查、文件引用、对话历史，以及多标签页多对话功能。

**JetBrains** 有一个官方的 beta 插件，可在 JetBrains Marketplace 获取，支持 IntelliJ IDEA、WebStorm、PyCharm 和其他 JetBrains IDE。

**Cursor** 和 **Windsurf**（VS Code 分支）也都支持 Claude Code 扩展。

## 你的第一次会话

导航到任何项目目录并启动 Claude Code：
```
cd my-project
claude
```

你会看到欢迎消息和提示符。直接用自然语言输入你想让 Claude 做的事：

```
What files are in this project and what does it do?
```

Claude 会读取你的文件、分析结构，并给你一个概要。从这里开始，你可以让它做修改、修复 bug、运行测试或解释代码。当 Claude 需要执行编辑文件或运行命令等操作时，它会先征得你的许可。

就是这样——你已经准备好了。前往下一个模块学习让 Claude Code 真正强大的 slash command。
# Slash Commands

Slash command 是在交互会话中控制 Claude Code 行为的最快方式。在任何提示符处输入 `/` 即可查看完整命令列表，或输入几个字母进行筛选。本模块涵盖你日常会使用的内置命令。

## 发现命令

在提示符处输入 `/`，会出现一个包含所有可用命令的菜单。开始输入即可筛选——输入 `/co` 会缩小到 `/compact`、`/color`、`/config`、`/context`、`/cost`、`/copy`。用方向键导航，回车选择。当前设置下不可用的命令会自动隐藏，所以你看到的都是可以工作的命令。

刚接触 Claude Code？试试 `/powerup`——它会运行带有动画演示的交互式课程，直接在 CLI 中带你了解核心功能。

有些命令可以直接接受参数：`/compact focus on the API layer`、`/model opus`、`/effort high`、`/rename auth-refactor`。其他像 `/context`、`/cost` 和 `/status` 则无需参数直接运行。

```
/compact focus on the payment service
```

## 命令分类

内置命令可分为几个类别。了解分类有助于你找到正确的命令，而不用记住所有命令。

**上下文管理** — 控制 Claude 能看到多少对话内容：
- `/context` — 显示上下文使用量的可视化网格
- `/compact` — 压缩对话，可传入指令控制保留内容，如 `/compact keep the migration plan, drop the debugging`
- `/clear` — 完全重新开始

**会话工具** — 管理和回顾工作：
- `/rename my-feature` — 给会话一个可读的名称
- `/resume` — 继续之前的会话
- `/branch` — 创建并行对话，探索替代方案而不丢失当前状态
- `/rewind` — 回滚到之前的某个节点
- `/export` — 将会话保存到文件或剪贴板

**配置** — 在会话中调整 Claude 的行为：
- `/model` — 在可用模型之间切换（Sonnet、Opus、Haiku，以及别名 `best`、`opusplan`）
- `/effort` — 设置推理深度：`low`、`medium`、`high`、`max` 或 `auto`
- `/permissions` — 管理 Claude 不需要询问就能做的事
- `/config` — 打开设置菜单

**诊断** — 出问题时提供帮助：
- `/cost` — 显示会话成本、时长、代码变更和 token 使用量
- `/status` — 显示版本、模型和账户信息
- `/doctor` — 检查安装健康状况
- `/diff` — 打开交互式查看器查看未提交的变更，适合提交前审查

```
/context
/compact keep the auth refactor plan
/model opus
/effort high
/cost
```
# 记忆与上下文持久化

Claude Code 中的记忆是指跨会话持久化的上下文。与每次重置的对话窗口不同，记忆文件在每次 Claude Code 启动时自动加载。本模块解释记忆文件的层级结构、如何创建和更新它们，以及自动记忆在后台如何工作。

## 记忆层级

Claude Code 有两个主要记忆系统：你编写的 `CLAUDE.md` 文件，以及 Claude 自己编写的自动记忆。官方文档记录的 `CLAUDE.md` 位置包括托管策略（组织级）、项目指令（`CLAUDE.md` 或 `.claude/CLAUDE.md`）、用户指令（`~/.claude/CLAUDE.md`）和本地指令（`./CLAUDE.local.md`——个人项目特定，被 gitignore）。

项目记忆是你最常使用的。它是一个提交到 git 并与团队共享的 markdown 文件。把你的技术栈、命名规范、常用命令和非显而易见的注意事项放在这里。用户记忆用于跨所有项目的个人偏好——你喜欢的设计模式、你希望代码如何被解释、你总是使用的工具。

对于大型项目，可以将指令拆分到 `.claude/rules/*.md` 文件中。规则可以对项目全局生效，也可以通过 frontmatter 限定到特定路径。一个带有 `paths: src/api/**/*.ts` 的规则只会在 Claude 处理匹配文件时激活：

```
---
paths: src/api/**/*.ts
---
All API endpoints must validate input with Zod. Return 400 with field-level errors on validation failure.
```

## 创建和更新记忆

最快的方式是使用 `/init`。在项目目录中运行它，Claude 会分析代码库生成一个起始 `CLAUDE.md`。使用 `CLAUDE_CODE_NEW_INIT=1 claude` 可以启动交互式多阶段设置流程。

对于较大的编辑，`/memory` 会在系统编辑器中打开你的记忆文件。做出更改、保存，Claude 会自动重新加载。如果你想让 Claude 自动记住某件事，自然地告诉它就行，比如"记住 API 测试需要 Redis"。如果你想把它写入 `CLAUDE.md`，明确要求 Claude 将其添加到那里。`@path/to/file` 导入语法让你可以引用已有的文档，而不是复制内容：

```
# Project Standards

@README.md
@docs/architecture.md
@package.json
```

导入支持最多五层嵌套。来自外部路径的首次导入会触发审批对话框。

## 自动记忆

自动记忆是一个目录，Claude 在会话期间将笔记写入其中——它发现的模式、项目特定的行为、调试洞察。`~/.claude/projects/<project>/memory/MEMORY.md` 的前 200 行或 25KB（以先到者为准）在会话启动时自动加载。额外的主题文件（`debugging.md`、`api-conventions.md`）按需加载。

你不需要手动维护自动记忆；Claude 自行处理写入。如果你想修正或补充 Claude 的笔记，可以读取和编辑这些文件。你可以在 `/memory` 中切换它，通过 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 claude` 为单次会话禁用它，或在设置中设置 `autoMemoryEnabled`。要将目录移到同步位置或自定义路径，在用户或本地设置中设置 `autoMemoryDirectory`：

```json
{
  "autoMemoryEnabled": true,
  "autoMemoryDirectory": "/path/to/shared/memory"
}
```

在有许多 `CLAUDE.md` 文件的大型 monorepo 中，使用设置中的 `claudeMdExcludes` 跳过不相关的文件：

```json
{
  "claudeMdExcludes": ["packages/legacy-app/CLAUDE.md", "vendors/**/CLAUDE.md"]
}
```

Claude 还会加载在当前工作目录之上找到的 `CLAUDE.md` 文件，并在你工作到子目录时按需加载子目录的 `CLAUDE.md` 文件。在 monorepo 中，`claudeMdExcludes` 可以帮助将不相关的指令排除在上下文之外。
