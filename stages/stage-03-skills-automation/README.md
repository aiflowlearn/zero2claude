# Skills

Skills 是 Claude 根据上下文自动发现和使用的可复用能力。它们比简单的命令更强大：支持渐进式加载以保持轻量、动态 shell 上下文注入、子 agent 隔离和调用控制。本模块将展示如何设计和构建有效的 skills。

## Skills 如何加载

Claude 保持 skill 加载的轻量化。Skill 描述会被加载，让 Claude 知道有哪些可用能力。完整的 `SKILL.md` 内容仅在 skill 被调用时才加载，支撑文件仅在需要时才被读取。

这意味着你可以安装很多 skills 而不会淹没上下文窗口。Claude 从描述中知道它们的存在，然后只为它决定使用的 skills 加载实际指令。

Skills 存放在 `.claude/skills/<name>/SKILL.md`（项目作用域，提交到 git）或 `~/.claude/skills/<name>/SKILL.md`（个人作用域）。插件 skills 使用 `plugin-name:skill-name` 命名空间，因此不会与项目或个人 skills 冲突。当非插件 skills 同名时，优先级顺序为 enterprise > personal > project。

Claude 还会从项目根目录子目录中嵌套的 `.claude/skills/` 目录自动发现 skills。例如，如果你在 `packages/frontend/` 内工作，Claude 也会找到 `packages/frontend/.claude/skills/` 中定义的 skills。这使得 skills 在 monorepo 设置中很容易与特定包或服务共置。

```
.claude/skills/code-review/
├── SKILL.md          # 指令（必需）
├── templates/
│   └── review-checklist.md
└── scripts/
    └── analyze-metrics.py
```

## 编写有效的 Skill 描述

description 字段是 skill 中最重要的部分。它控制 Claude 何时自动调用该 skill，必须包含足够的信号让 Claude 将其与真实用户请求匹配。像 "helps with code" 这样模糊的描述永远不会触发。包含具体触发词的明确描述才有效：

```yaml
---
name: security-review
description: Scan code for security vulnerabilities including injection flaws, authentication issues, and data exposure. Use when reviewing code changes, preparing a PR, or when the user mentions security, vulnerabilities, or audit.
---
```

包含任务类型（"scan"、"generate"、"analyze"）、主题领域（"security"、"API"、"database"）和显式触发短语（"when the user mentions"、"use when"）。skill 列表会将每个条目的 `description` 加 `when_to_use` 文本截断到 1,536 个字符，因此要把关键用例放在前面，溢出的触发短语推到 `when_to_use` 中：

```yaml
---
name: security-review
description: Scan code for security vulnerabilities including injection flaws, authentication issues, and data exposure.
when_to_use: When reviewing code changes, preparing a PR, or when the user mentions security, vulnerabilities, or audit.
---
```

Claude 将 skill 描述的总空间预算在上下文窗口的约 1%，需要时有 8,000 字符的回退值，`SLASH_COMMAND_TOOL_CHAR_BUDGET` 可以提高上限。运行 `/context` 查看 skills 是否被排除在列表之外。

支撑文件可以在不膨胀 Level 2 上下文的情况下扩展 skill。使用相对路径从 `SKILL.md` 引用它们：

`For the full review checklist, see [templates/review-checklist.md](templates/review-checklist.md).`

Claude 在需要时通过 bash 读取支撑文件。保持 `SKILL.md` 在 500 行以内；将详细的参考资料放在单独的文件中。

## 动态上下文和调用控制

`!command` 语法在 skill 内容到达 Claude 之前执行 shell 命令。输出会被内联——Claude 只看到结果，看不到命令。这就是你给 skills 提供实时上下文的方式：

```yaml
---
name: pr-summary
description: Summarize pull request changes. Use when asked to review or summarize a PR.
context: fork
agent: Explore
---
## PR context
- Diff: !`gh pr diff`
- Comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

Summarize the intent and key changes in this pull request.
```

`shell` 字段指定 `!command` 块使用哪个 shell。在启用了 PowerShell 工具的 Windows 上（`CLAUDE_CODE_USE_POWERSHELL_TOOL=1`），设置为 `powershell` 而不是默认的 `bash`：

```yaml
---
name: windows-helper
description: Manage Windows services and configurations
shell: powershell
---
```

两个 frontmatter 字段控制谁可以调用 skill。`disable-model-invocation: true` 意味着只有用户可以通过 `/skill-name` 调用——Claude 永远不会自动触发它。将其用于任何有副作用的 skill（部署、推送、发送）。`user-invocable: false` 将 skill 从 `/` 菜单中隐藏，但仍允许 Claude 自动调用——适合不适合作为命令的后台知识型 skills。

`paths:` 接受 YAML glob 列表，限定 skill 何时适用。设置后，skill 仅在工作目录匹配某个 glob 时才加载。这防止了项目特定的 skills 污染无关的会话：

```yaml
---
name: api-generator
description: Generate REST API endpoints from schema definitions.
paths: ["src/**/*.ts", "tests/**"]
---
```

`effort` 控制 skill 的推理深度。值为 `low`、`medium`、`high`、`xhigh` 和 `max`（仅限会话）。`low` 用于快速查找或样板生成，`medium` 用于大多数任务，`high` 用于需要仔细推理的深度分析：

```yaml
---
name: security-review
description: Scan code for security vulnerabilities.
effort: high
---
```

`context: fork` 在拥有独立上下文窗口的隔离子 agent 中运行 skill。`agent` 字段指定 agent 类型：`Explore` 用于只读研究，`Plan` 用于规划，`general-purpose` 用于需要所有工具的任务。子 agent 完成繁重工作的同时，主对话保持干净。

`model` 字段指定 skill 激活时使用哪个模型。当任务受益于特定模型的优势时很有用（例如 `opus` 用于复杂推理，`sonnet` 用于快速执行）：

```yaml
---
name: deep-analysis
description: Thoroughly analyze the codebase for a specific pattern or issue
context: fork
agent: Explore
model: opus
disable-model-invocation: true
---
Analyze $ARGUMENTS across the entire codebase:
1. Use Glob and Grep to find all occurrences
2. Read each file and understand context
3. Summarize patterns, inconsistencies, and recommendations
```

## 参数和工具访问

Skills 通过两种方式接受参数。`$ARGUMENTS` 捕获命令名之后的所有内容作为单个字符串。`$0`、`$1`、`$2` 捕获各个空格分隔的参数。两者在提示词到达 Claude 之前被替换。`argument-hint` 改善斜杠菜单自动补全，显示 skill 期望的参数：

```yaml
---
name: review-pr
description: Review a GitHub PR by number
argument-hint: "<pr-number> <priority>"
allowed-tools: Bash(gh *), Read, Grep, Glob
---
Review PR #$0 with priority $1. Focus on security and performance.
Reference our standards in [standards/code-review.md](standards/code-review.md).
```

用法：`/review-pr 456 high`——`$0` 变为 `456`，`$1` 变为 `high`。

`allowed-tools` 限制 skill 运行时可以使用哪些工具，遵循与权限规则相同的模式语法。适用于只应读取或只与特定 CLI 工具交互的 skills。

`.claude/commands/*.md` 中的旧版命令文件仍然有效，但 skills 是推荐格式。如果两者同名，skill 优先。

## 内置 Skills

Claude Code 附带内置 skills，无需安装即可使用。`/less-permission-prompts`（v2.1.112 新增）会扫描你的对话记录中常见的只读 Bash 和 MCP 工具调用，然后为你的 `.claude/settings.json` 提出一个优先级允许列表。在几个会话后运行它，生成针对你实际工作流量身定制的权限配置：

`/less-permission-prompts`
# Hooks

使用事件驱动的 hooks 自动执行验证、格式化、通知和安全检查。

Hooks 是在 Claude Code 会话中特定事件发生时自动执行的脚本。它们通过 stdin 接收 JSON 输入，通过退出码和 JSON 输出传递结果。Command hooks 是确定性的、可组合的、可测试的、与语言无关的。Prompt hooks 和 agent hooks 使用 Claude 模型进行评估，因此它们的行为是非确定性的。本模块涵盖 hook 系统、关键事件以及如何编写有用的 hooks。

## Hook 架构和配置

Hooks 在设置文件的 `hooks` 键下配置。每个事件有一个 matchers 数组，每个 matcher 有一个 hook 定义数组。`matcher` 字段是一个与工具名称匹配的正则表达式——`"Bash"` 精确匹配，`"Write|Edit"` 匹配任一，`"*"` 匹配所有工具，`"mcp__github__.*"` 匹配所有 GitHub MCP 工具。

```
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py\"",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Matchers 还支持条件性的 `if` 字段（v2.1.85），使用权限规则语法进一步过滤 hook 何时触发。`matcher` 按名称选择工具，`if` 缩小到该工具的特定调用。当你只关心工具调用的一个子集时很有用——例如，拦截 `git push` 命令而不在每次 Bash 调用时运行：

```
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "if": "Bash(git push*)",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/check-push.sh"
          }
        ]
      }
    ]
  }
}
```

`if` 模式遵循与权限规则相同的语法——`Bash(git *)` 匹配任何 git 命令，`Write(src/**/test_*.py)` 匹配测试文件写入，等等。带有 `if` 字段的 hook 仅在 `matcher` 和 `if` 条件都匹配时才触发。

Claude Code 支持 30 多个 hook 事件。日常工作最有用的是 `PreToolUse`（在工具运行前验证，可以阻止）、`PostToolUse`（在工具运行后观察或响应，可以添加上下文）、`UserPromptSubmit`（在 Claude 处理之前拦截用户输入）和 `Stop`（Claude 完成响应时运行检查）。还有权限处理事件（`PermissionRequest`）、通知事件、子 agent 生命周期事件（`SubagentStart`、`SubagentStop`）、失败事件（`PostToolUseFailure`、`StopFailure`）、配置变更事件、文件监视事件（`FileChanged`）、上下文压缩事件（`PreCompact`、`PostCompact`）和 worktree 管理事件。

几个较新的事件扩展了 hooks 可以响应的范围。`CwdChanged`（v2.1.83）在工作目录变更时触发，实现类似 direnv 的响应式环境管理——例如，当 Claude 进入项目目录时自动加载环境变量。`TaskCreated`（v2.1.84）在使用 `TaskCreate` 工具时触发，可以在新任务产生时记录或验证。`WorktreeCreate`（v2.1.84）在创建 worktree agent 时触发，支持 `type: "http"` 用于远程通知——在并行工作开始时通知外部服务很有用。`Elicitation`（v2.1.76）在 MCP 服务器通过交互式对话框请求结构化用户输入时触发，可以在对话框显示给用户之前拦截和修改。`ElicitationResult`（v2.1.76）在用户响应 MCP 对话后触发，可以在响应发回 MCP 服务器之前拦截和覆盖。

Hook 脚本通过 stdin 接收 JSON。Python hook 这样读取：

```
import json, sys
data = json.load(sys.stdin)
tool_name = data.get("tool_name", "")
tool_input = data.get("tool_input", {})
```

退出码 `0` 表示成功（解析 JSON stdout 获取输出）。退出码 `2` 表示阻断错误——Claude 停止并显示你的 stderr 消息。任何其他退出码是非阻断警告，在详细模式下显示。

## 常见 Hook 类型和模式

Hooks 可以四种方式运行。`command` hooks 执行本地 shell 命令。`prompt` hooks 让 Claude 评估一个提示词，通常在 `Stop` 或 `SubagentStop` 上使用。`agent` hooks 生成一个子 agent 进行多步验证。`http` hooks 将相同的 JSON 负载 POST 到 webhook 端点，适用于远程日志或策略服务。HTTP hooks 在 headers 中支持环境变量插值，这些变量必须显式列入允许列表。

## 常见 Hook 模式

文件保存时自动格式化是最有用的 hooks 之一。对 `Write|Edit` 的 `PostToolUse` hook 会自动运行你的格式化工具，所以 Claude 的输出总是整洁的：

```
#!/bin/bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | python3 -c "import sys,json; print(json.load(sys.stdin).get('tool_input',{}).get('file_path',''))")
case "$FILE" in
  *.ts|*.tsx|*.js) prettier --write "$FILE" 2>/dev/null ;;
  *.py) black "$FILE" 2>/dev/null ;;
  *.go) gofmt -w "$FILE" 2>/dev/null ;;
esac
exit 0
```

写入时的安全扫描使用 `PostToolUse` 和 `additionalContext` 输出来警告 Claude 它刚写入的潜在密钥：

```
SECRET_PATTERNS = [
    (r"api[_-]?key\s*=\s*['\"][^'\"]+['\"]", "Potential hardcoded API key"),
    (r"password\s*=\s*['\"][^'\"]+['\"]", "Potential hardcoded password"),
]
# ... check content, then:
output = {"hookSpecificOutput": {"hookEventName": "PostToolUse",
  "additionalContext": f"Security warnings: {'; '.join(warnings)}"}}
print(json.dumps(output))
```

阻断危险命令使用 `PreToolUse` 和正则检查，退出码为 2：

```
BLOCKED = [(r"\brm\s+-rf\s+/", "Blocking dangerous rm -rf /")]
for pattern, message in BLOCKED:
    if re.search(pattern, command):
        print(message, file=sys.stderr)
        sys.exit(2)
```

## 进阶：Prompt Hooks 和组件作用域

对于 `Stop` 和 `SubagentStop` 事件，hook 类型 `"prompt"` 使用 LLM 评估任务完成情况。LLM 读取对话并返回关于是否让 Claude 停止还是继续工作的结构化决定。这对于有明确完成标准的任务非常强大：

```
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check: 1) Were all files modified? 2) Do tests pass? 3) Is the PR description updated? If anything is missing, explain what.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

Hook 类型 `"agent"` 生成一个子 agent 来做评估——与 prompt hooks（单轮）不同，agent hooks 可以使用工具并执行多步推理。当检查需要读取文件或运行命令时使用它。

Hooks 还可以使用 `hooks` frontmatter 字段限定到单个 skills 和 agents。skill frontmatter 中的 `PreToolUse` hook 仅在该 skill 执行期间触发：

```
---
name: production-deploy
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/production-safety-check.sh"
          once: true
---
```

`once: true` 标志使 hook 在每个会话中只运行一次，而不是在每次匹配的工具使用时都运行。适用于只需执行一次的设置检查。
# Model Context Protocol (MCP)

使用 Model Context Protocol 将 Claude 连接到外部服务、数据库和 API。

MCP (Model Context Protocol) 让 Claude 实时访问外部服务。与存储静态上下文的记忆文件不同，MCP 连接让 Claude 查询实时数据——你的 GitHub issues、生产数据库、Slack 频道或任何带有 MCP 服务器的服务。本模块涵盖添加服务器、理解作用域和有效使用 MCP 工具。

## 添加 MCP 服务器

添加服务器最快的方式是 `claude mcp add` 命令。选择与服务器类型匹配的传输方式：`http` 用于远程服务器，`stdio` 用于本地运行的进程，`sse` 用于尚未迁移到 HTTP 的旧远程服务器。_（注意：SSE 已弃用——在可用时使用 HTTP 服务器。）_ 在原生 Windows 上，启动基于 `npx` 的 stdio 服务器时通常使用 `cmd /c`。

```
# Add a remote HTTP server
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Add a local Node.js server via stdio
claude mcp add --transport stdio github -- npx @modelcontextprotocol/server-github

# Add with an auth header
claude mcp add --transport http my-api https://api.example.com/mcp \
  --header "Authorization: Bearer $MY_TOKEN"
```

使用 `claude mcp list`、`claude mcp get <name>` 和 `claude mcp remove <name>` 管理你的服务器。会话内的 `/mcp` 命令显示活动连接并触发需要浏览器认证的服务器的 OAuth 流程。其他有用的命令包括 `claude mcp reset-project-choices`、`claude mcp add-from-claude-desktop` 和 `claude mcp serve`（当你想让 Claude Code 本身充当 MCP 服务器时）。

MCP 配置存放在 `~/.claude.json`（你的本地用户配置）或项目根目录的 `.mcp.json`（与团队共享）中。`.mcp.json` 文件提交到 git，首次使用时会提示队友批准。环境变量展开在所有配置字段中有效——使用 `${VAR:-default}` 设置回退值：

```
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

在 Claude.ai 中配置的 MCP 连接器也可以自动出现在 Claude Code 中。如果你通过 Web 界面设置了服务器，它会在你的 CLI 会话中可用，无需单独的本地配置。当同一服务器在本地和 Claude.ai 都配置了时，会自动去重，避免建立到同一服务的两个连接。

MCP 配置有三个作用域。Local 作用域（存储在 `~/.claude.json` 中你项目的键下）是私有的——只有你，只有这个项目。Project 作用域（`.mcp.json`）通过 git 与团队共享。User 作用域（`~/.claude.json` 全局）适用于你的所有项目。

当同一服务器在多个作用域中定义时，本地配置优先。这让你可以用本地版本覆盖团队范围的服务器配置进行测试，而不影响其他人。

MCP prompts 以斜杠命令形式出现，使用模式 `/mcp__servername__promptname`。MCP 资源可以使用 `@server:protocol://resource/path` 内联引用。工具搜索默认启用——MCP 工具是延迟的，按需发现，所以只有 Claude 在任务中实际使用的工具会进入上下文。单个 MCP 工具描述和服务器指令各自限制在 2KB，防止任何单个服务器消耗过多上下文。

子 agent 作用域的 MCP 让你给特定 agent 访问会话其余部分不需要的服务器：

```
---
name: data-analyst
description: Analyze production data
mcpServers:
  - database
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
---
```

## 实际使用模式

连接 GitHub MCP 后，你可以使用自然语言处理 PR、issue 和 commit。Claude 查询服务器、获取实时数据并响应：

```
List all open PRs that haven't been reviewed in more than 3 days.
Create an issue for the login timeout bug with medium priority.
/mcp__github__pr_review 456
```

数据库 MCP 支持自然语言查询，无需自己写 SQL：

```
Find all users who placed more than 5 orders in the last 30 days.
What's the average order value by country for Q1 2026?
```

对于复杂工作流，多个 MCP 服务器可以自然组合。一个日报工作流可能：从 GitHub MCP 获取 PR 指标，从数据库 MCP 查询销售数据，使用文件系统 MCP 写报告，通过 Slack MCP 发布——全部在单个会话中完成。

MCP 对话（elicitation）让服务器暂停工作流并请求用户的结构化输入。当服务器需要它自己无法获取的信息时——OAuth 授权、破坏性操作前的确认、带有项目特定参数的表单——它会触发交互式对话框。用户看到表单字段或浏览器 URL，提供响应，服务器从暂停处继续。`Elicitation` 和 `ElicitationResult` hooks 让你以编程方式拦截或自定义这些对话框。

安全最佳实践：始终使用环境变量存储凭证，不要将 token 提交到 git，只需要查询数据时使用只读 token，将服务器访问范围限制到所需的最小权限。对于企业部署，`managed-mcp.json` 让管理员在整个组织范围内强制执行允许的服务器列表。

其他值得了解的重要 MCP 能力：工具列表可以在服务器宣布变更时动态更新，大型 MCP 输出有上限以避免上下文爆炸。
