# Subagent 子代理

将复杂任务委托给专业的 AI Agent，每个 Agent 拥有独立的上下文窗口和自定义 system prompt。

Subagent 让 Claude 将工作委托给专业的 AI 助手，每个助手有自己的上下文窗口、工具集和 system prompt。它们防止长任务中的上下文污染，支持并行执行，并允许你将领域专业知识编码到可复用的 Agent 中。本模块涵盖创建、配置和有效使用 Subagent。

## 创建 Subagent

Subagent 是带有 YAML frontmatter 的 markdown 文件。你可以通过 `--agents` CLI 参数为单次会话定义它们，放在 `.claude/agents/` 中用于项目范围（提交到 git），或放在 `~/.claude/agents/` 中用于个人范围（所有项目）。插件也可以打包 Agent。优先级为 managed（策略）> CLI 定义 > 项目 > 用户 > 插件 > 内置。`/agents` 命令提供交互式菜单来创建、编辑和管理它们。

frontmatter 定义 Agent 的身份。markdown 正文是它的 system prompt —— 像给专家写简报一样来写：

```
---
name: security-reviewer
description: Security-focused code reviewer. Use proactively after writing authentication, authorization, or data handling code.
tools: Read, Grep, Glob
---

You are a senior security engineer specializing in application security.

Review priorities:
1. Authentication and authorization flaws
2. Injection vulnerabilities (SQL, XSS, command)
3. Data exposure and sensitive information handling
4. Cryptographic weaknesses
5. Insecure direct object references

For each finding, provide: severity (Critical/High/Medium/Low), location (file:line), description, and a concrete fix with code example.

When invoked: run `git diff HEAD` first to focus on changed code.
```

`tools` 字段限制 Agent 可以使用哪些工具。安全审查员只需要 `Read`、`Grep` 和 `Glob` —— 没有写权限。实现类 Agent 需要完整的工具集。限制工具使 Agent 更安全，行为更可预测。如果省略 `tools`，Agent 将继承所有可用工具。

## 配置选项

除了基本的工具访问，frontmatter 还支持几个强大的选项。`model` 设置 Agent 使用的模型 —— `haiku` 用于快速轻量任务，`sonnet` 用于均衡工作，或 `opus` 用于复杂推理。你也可以使用 `inherit` 来继承父级的模型。`effort` 控制支持推理深度的模型（如 Sonnet 4.6 和 Opus 4.6）的推理深度，`max` 保留给 Opus 4.6。`maxTurns` 限制 Agent 可以运行多长时间。`permissionMode` 设置权限级别。其他有用的字段包括 `disallowedTools`、用于预加载选定 skill 的 `skills`、用于 Agent 范围 MCP 访问的 `mcpServers`，以及用于自动提交第一轮的 `initialPrompt`。

`memory` 为 Agent 提供跨会话的持久存储。Agent 内存目录下 `MEMORY.md` 文件的前 200 行会自动加载到其 system prompt 中 —— Claude 在学习到新内容时会写入这个文件：

```
---
name: researcher
memory: user
description: Long-running research assistant with persistent notes
---
You are a research assistant. Check your MEMORY.md at session start to recall previous findings. Update it with new discoveries.
```

`isolation: worktree` 为 Agent 提供自己的 git worktree 和分支，可以在不影响主工作树的情况下进行更改。当 Agent 完成后，它返回 worktree 路径和分支名供你审查和合并。如果没有做任何更改，worktree 会自动清理。使用 worktree 隔离的 Agent 还可以使用 `ExitWorktree` 工具在任务结束前显式离开 worktree —— 当 Agent 需要在任务中途交接或提前发出完成信号时很有用。

`background: true` 使 Agent 始终作为后台任务运行，释放主对话。按 `Ctrl+B` 可以将当前正在运行的 Agent 转入后台。

## 使用和链式调用 Subagent

当任务描述匹配 Agent 的 `description` 字段时，Claude 会自动调用 Agent。"use proactively" 等短语可以鼓励委托，但当你需要特定 Agent 时，显式调用是可靠的方式。使用 `@"agent-name (agent)"` 语法可以保证使用特定 Agent，绕过自动匹配。

通过自然语言的显式调用也可以：

```
Use the security-reviewer agent to audit the new auth module.
Have the test-engineer agent write integration tests for the payment service.
Ask the debugger agent to investigate the memory leak in src/workers/queue.ts.
```

Agent 可以按顺序链式调用，一个的输出作为下一个的输入。你也可以用 `claude agents` 列出所有已配置的 Agent，通过 `claude --agent <name>` 运行特定 Agent 的完整会话，并用 `Agent(...)` 工具白名单限制协调器可以生成哪些 Agent。

```
First use the code-analyzer agent to find performance bottlenecks, then use the optimizer agent to fix them.
```

Claude Code 内置了几个你不需要创建的 Agent：`general-purpose` 处理广泛的多步任务，`Explore` 使用 Haiku 进行快速只读代码库分析，`Plan` 在呈现实现计划之前研究代码库，`claude-code-guide` 回答关于 Claude Code 功能的问题。Agent 还可以恢复，允许 Claude 在工作流跨越多轮时通过 ID 继续之前的 Agent 对话。

实验性的 Agent Teams 功能（需要 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 或 `--agent-teams` CLI 参数）通过共享任务列表和邮箱协调多个并行工作的 Claude 实例。这适用于大型多文件项目，其中独立的 Agent 可以同时处理不同部分而不会互相干扰。`SendMessage` 在向已停止的 Agent 发送消息时会自动恢复它，因此你不再需要在通信之前显式恢复 Agent。
# 高级功能

Claude Code 有一组高级用户在复杂或有风险工作中会用到的高级功能。Plan mode、Extended Thinking、Auto Mode、Sandbox 和无头操作都以根本性的方式改变了 Claude 的工作方式。本模块深入介绍每一个功能。

## Plan Mode 和 Extended Thinking

Plan mode 将思考和执行分离。当你激活它时，Claude 首先研究代码库并创建详细的实现计划。你审查并可选地修改计划，然后 Claude 执行它。这防止了 Claude 在完全理解问题之前就开始编码的常见失败模式。

使用 `/plan ` 激活，或使用 `--permission-mode plan` CLI 参数，或 `Shift+Tab` 切换权限模式。使用 `Ctrl+G` 在外部编辑器中打开当前计划进行详细修改后再批准。`opusplan` 模型别名将计划阶段路由到 Opus，执行阶段路由到 Sonnet：

```
claude --model opusplan "redesign the database schema for multi-tenancy"
```

Extended Thinking 给 Claude 更多时间在响应前进行推理。用 `Option+T`（macOS）或 `Alt+T` 切换。`/effort` 命令设置推理深度：`low`、`medium`、`high`、`xhigh` 或 `max`（仅当前会话）。使用 `export CLAUDE_CODE_EFFORT_LEVEL=high` 按会话设置。对于需要最大推理的提示，包含单词 "ultrathink" —— 它会激活深度推理模式，无论 effort 设置如何。

Plan mode 加上高 effort 的组合对于复杂架构决策非常强大：

```
claude --permission-mode plan --effort high --model opusplan "migrate from REST to GraphQL"
```

## Ultraplan：云端计划

Ultraplan 通过将计划交给 Claude Code on the web 会话来扩展 Plan mode。Claude 在云端起草计划，同时你的终端保持空闲。然后你在浏览器中打开它，对特定部分评论、请求修订，并选择在哪里执行。

三种启动方式：`/ultraplan ` 命令，在普通提示中包含单词 "ultraplan"，或从已完成的本地计划对话框中选择 "Refine with Ultraplan on the web"。

启动后，提示符处会出现状态徽章：`◇ ultraplan` 正在起草，`◇ ultraplan needs your input` 当 Claude 有问题时，`◆ ultraplan ready` 当计划准备好审查时。在 claude.ai 上打开会话链接进行审查 —— 你可以对特定部分留下行内评论、添加 emoji 反应，并在批准前请求修订。

当你批准后，两条执行路径：
* **在 web 上执行** —— Claude 在云端实现计划，你审查 diff 并从浏览器打开 PR
* **发送回终端** —— 计划传送到你的 CLI 进行本地实现，拥有对环境的完全访问

```
/ultraplan migrate the auth service from sessions to JWTs
```

Ultraplan 需要 claude.ai 订阅和已连接的 GitHub 仓库。在 Bedrock、Vertex AI 或 Foundry 上不可用。

## Auto Mode 和权限控制

Auto Mode 是一种研究预览权限模式，使用后台安全分类器来决定工具调用是否可以安全运行而无需提示。它专为更高自主性的工作流设计，同时在对风险操作保持防护。

使用方式与其他权限模式相同：在权限设置中选择 `auto`，或在你的设置中该模式可用时用 `Shift+Tab` 切换到它。组织可以使用 `autoMode` 设置块来调整 Auto Mode 将哪些视为可信基础设施。

开箱即用，Auto Mode 对看起来像数据泄露、危险 shell 执行或影响生产环境的更改的操作采取保守态度。当权限检查停滞时，旋转器变红 —— 明确表明正在进行检查而不是工具在运行。如果你的团队有 Auto Mode 应视为正常的安全仓库、内部域名、存储桶或服务，在 `autoMode.environment` 中定义它们。

自定义 `autoMode.allow`、`autoMode.soft_deny` 或 `autoMode.environment` 时，包含特殊的 `"$defaults"` token 以保留内置规则并在旁边添加你的规则。没有 `"$defaults"`，你的数组将完全替换默认值：

```
{
  "autoMode": {
    "allow": ["$defaults", "Bash(terraform *)"],
    "environment": ["$defaults", "Internal API: api.corp.example.com"]
  }
}
```

权限模式跨越一个光谱。`default` 自由读取但超出范围的操作需要提示。`acceptEdits` 自动批准会话的文件编辑，受保护目录的写入除外。`plan` 切换到计划优先的研究模式。`auto` 使用分类器。`dontAsk` 只运行预先批准的工具并拒绝其他所有操作。`bypassPermissions` 跳过大多数权限提示，但写入受保护目录（`.git`、`.claude`、`.vscode`、`.idea`、`.husky`）仍需要确认。`--dangerously-skip-permissions` 参数是 `--permission-mode bypassPermissions` 的简写 —— 故意令人警惕的名称使安全权衡变得明确，因此仅限受信任的 CI/CD 管道使用。

使用 `--permission-mode ` 参数以任何模式启动会话。它接受 `default`、`acceptEdits`、`plan`、`auto`、`dontAsk` 或 `bypassPermissions`，并覆盖你设置文件中的 `defaultMode` —— 因此你可以为一次性自动化固定更严格的模式而无需编辑配置。同样的参数与 `-p` 一起用于非交互式运行，`dontAsk` 只能通过此参数激活（不在 `Shift+Tab` 循环中）：

```
claude --permission-mode plan "draft the migration"
claude -p "audit dependencies" --permission-mode dontAsk
```

在设置中设置默认值，这样大多数会话都以你想要的模式启动，无需传递参数：

```
{
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```

为你的环境自定义 Auto Mode：

```
{
  "autoMode": {
    "environment": [
      "Source control: github.example.com/acme-corp and all repos under it",
      "Trusted internal domains: *.corp.example.com, api.internal.example.com"
    ]
  }
}
```

## 编程式和 Sandbox 操作

使用 `claude -p "your prompt"` 以编程方式运行 Claude Code 会非交互式执行。输出到 stdout，使其可与 shell 管道和自动化系统组合。与 `--output-format json` 结合用于结构化输出。使用 `--permission-mode bypassPermissions` 进行完全自动化的 CI/CD 使用。在这些会话中运行的 Hooks 可以通过 `$CLAUDE_EFFORT` 环境变量读取当前的 effort 级别。

```
# Automated code review in CI
git diff HEAD~1 | claude -p "review these changes for security issues" \
  --output-format json \
  --permission-mode bypassPermissions

# Generate docs for changed files
claude -p "generate JSDoc for all functions in $CHANGED_FILE" \
  --print --no-session-persistence
```

Sandbox 提供操作系统级别的文件系统和网络访问隔离。在会话中使用 `/sandbox` 启用。在 Sandbox 模式下，Claude 只能访问你配置的已批准路径和网络规则。这对于在不受信任的代码上运行 Claude 或在需要严格边界的环境中运行 Claude 非常有价值。

在 `settings.json` 中使用 `sandbox.network.allowedDomains` 和 `sandbox.network.deniedDomains` 微调网络隔离。`allowedDomains` 白名单列出站流量允许的域名，而 `deniedDomains` 阻止特定域名，即使 `allowedDomains` 中更宽泛的通配符允许它们 —— `deniedDomains` 始终优先。两者都支持 `*.example.com` 这样的通配符：

```
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"],
      "deniedDomains": ["uploads.github.com"]
    }
  }
}
```

在受管部署中，`deniedDomains` 从**所有**设置源（managed、user、project、local）合并，无论 `allowManagedDomainsOnly` 如何。该参数只限制从哪些范围读取 `allowedDomains` —— 来自任何范围的拒绝规则始终被遵守，因此用户级别的阻止不能被企业策略静默丢弃。

在 Linux 和 WSL 上，使用 `sandbox.bwrapPath` 和 `sandbox.socatPath` 指定 bubblewrap 和 socat 的自定义二进制位置：

```
{
  "sandbox": {
    "bwrapPath": "/usr/local/bin/bwrap",
    "socatPath": "/usr/bin/socat"
  }
}
```

对于企业部署，受管设置通过平台原生的管理方式覆盖用户设置：macOS 上的 plist、Windows 上的 Registry、受管配置文件和按字母顺序合并的 `managed-settings.d/` drop-in。这与受管内存文件（如组织级别的 `CLAUDE.md` 指导）是分开的。

```
# Test headless with sandboxing
claude -p "analyze the security of this codebase" \
  --sandbox \
  --permission-mode plan \
  --output-format json
```

## Advisor Tool（实验性）

Advisor Tool 是一个实验性的双模型功能，允许一个更快、更低成本的执行器模型（如 Sonnet）在任务中途向更高智能的顾问模型（如 Opus）咨询战略指导。顾问阅读完整对话并生成计划或纠偏建议，然后执行器继续任务。这种模式适合长周期的 Agent 工作负载，其中大多数回合是机械性的，但拥有出色的计划至关重要。

使用 `/advisor` 命令启用。启用后，会话显示 "experimental" 标签和启动通知。执行器模型设置为主会话模型，顾问模型通过 `/advisor` 对话框选择。

## macOS/Linux 上的原生 Glob 和 Grep

在原生 macOS 和 Linux 构建上，`Glob` 和 `Grep` 工具被嵌入的 `bfs` 和 `ugrep` 二进制文件取代，可通过 Bash 工具使用。结果是在大型代码库上更快的文件搜索，无需单独的工具往返 —— Claude 发出单个 Bash 命令而不是调用专用工具，减少了延迟。

Windows 和 npm 安装的构建不受影响，继续使用原始的 Glob 和 Grep 工具。环境变量 `CLAUDE_CODE_GLOB_HIDDEN`、`CLAUDE_CODE_GLOB_NO_IGNORE` 和 `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` 在仍然使用原始工具的地方仍然适用。

## 使用 cleanupPeriodDays 进行会话清理

`settings.json` 中的 `cleanupPeriodDays` 设置控制会话文件在启动时自动删除前的保留时间。默认为 30 天，最小值为 1 —— 设置为 `0` 会被拒绝并显示验证错误。该设置还控制启动时自动删除孤立的 Subagent worktree（来自崩溃或中断的并行运行），前提是它们没有未提交的更改、没有未跟踪的文件、没有未推送的提交。你使用 `--worktree` 创建的 worktree 永远不会被此清理删除：

```
{
  "cleanupPeriodDays": 14
}
```

要在非交互模式下完全阻止写入转录，使用 `--no-session-persistence` 或 `CLAUDE_CODE_SKIP_PROMPT_HISTORY` 环境变量。

## 项目清除

当 `cleanupPeriodDays` 不够用，你想立即清除项目的所有 Claude Code 状态时，使用 `claude project purge`。它删除转录、任务列表、调试日志、文件编辑历史、提示历史和项目条目本身：

```
# Preview what would be deleted
claude project purge --dry-run

# Purge state for the current project
claude project purge

# Skip the confirmation prompt
claude project purge --yes

# Interactively choose which items to remove
claude project purge --interactive

# Purge state for every project at once
claude project purge --all
```

参数可以组合：`claude project purge --all --dry-run` 预览完整清除会删除什么。`-y` 和 `-i` 短形式也可以使用。

## 调试和平台环境变量

一些环境变量解锁了尚未作为命令或设置暴露的功能面。

`OTEL_LOG_RAW_API_BODIES=1` 发出完整的 API 请求和响应体作为 OpenTelemetry 日志事件 —— 在调试请求为何失败或 Claude 到底发送了什么给模型时设置它。之后要小心日志，因为请求体可能包含密钥。

`CLAUDE_CODE_USE_POWERSHELL_TOOL=1` 在 Linux 和 macOS 上启用 PowerShell 工具（需要 PATH 中有 `pwsh`）。在 Windows 上该工具正在逐步推出；设置为 `0` 可以显式退出。在 Windows 上启用 PowerShell 工具后，PowerShell 成为主要的 shell，而不是默认使用 Bash。

`DISABLE_UPDATES=1` 阻止所有更新路径，包括手动的 `claude update`。这比 `DISABLE_AUTOUPDATER`（只阻止自动更新）更严格，适用于锁定版本不能更改的企业部署。

`CLAUDE_CODE_HIDE_CWD=1` 在启动 logo banner 中隐藏工作目录。适用于屏幕录制或演示中不想泄露路径信息的场景。

`CLAUDE_CODE_NATIVE_CURSOR=1` 在输入光标处显示终端自己的光标而不是 Claude Code 绘制的块。原生光标遵循终端的闪烁、形状和焦点设置 —— 当你的终端配置了特定光标样式或无障碍需求时有用。

`CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE=1` 即使默认已更改，也将 Fast Mode 固定到 Claude Opus 4.6。它优先于 `CLAUDE_CODE_ENABLE_OPUS_4_7_FAST_MODE`，因此当你需要特定使用 Opus 4.6 时设置它，无论默认如何变化。

`CLAUDE_CODE_RESUME_PROMPT` 覆盖 Claude 在恢复中途结束的会话时注入的继续消息。默认是 `Continue from where you left off.`。长时间运行的 spawn 脚本可以设置更具指导性的启动消息；空字符串回退到默认值。

`CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1` 在 Anthropic 绑定的非必要流量被阻止时，将 "How is Claude doing?" 会话质量调查路由到你自己的 OpenTelemetry collector。调查评分仅作为 OTEL 事件发送到你配置的 collector —— 没有调查数据发送给 Anthropic。它在设置了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`、`DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 时适用，否则无效。`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY` 和你组织的产品反馈策略仍然优先。

`ANTHROPIC_WORKSPACE_ID` 是 workload identity federation 使用的工作区 ID。当你的联邦规则范围限定到多个工作区时设置它，以便 token 交换知道目标工作区 —— 没有它，范围过宽的规则无法选择工作区，交换会失败。当你的联邦规则范围限定到恰好一个工作区时，保持不设置。

```
# Capture full OTEL telemetry while reproducing an API bug
OTEL_LOG_RAW_API_BODIES=1 claude --print 'reproduce the failure'

# Enable PowerShell tool on macOS or Linux
CLAUDE_CODE_USE_POWERSHELL_TOOL=1 claude

# Block all updates on a locked-down machine
DISABLE_UPDATES=1 claude

# Hide the working directory in the startup banner
CLAUDE_CODE_HIDE_CWD=1 claude

# Use the terminal's own cursor at the input caret
CLAUDE_CODE_NATIVE_CURSOR=1 claude

# Pin fast mode to Opus 4.6 regardless of the default
CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE=1 claude

# Override the resume continuation message for an agent boot script
CLAUDE_CODE_RESUME_PROMPT="Resume the migration and stop after the next test run." \
claude --resume

# Route the session quality survey through your OTEL collector
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 \
CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1 claude

# Workload identity federation with a multi-workspace rule
ANTHROPIC_WORKSPACE_ID=ws_01abcd... claude
```

## Claude Code on the Web 和会话传送

Claude Code on the web 在 claude.ai/code 的 Anthropic 管理的云基础设施上运行任务。云会话即使关闭浏览器也会持续存在，你可以从 Claude 移动应用监控它们。

从终端使用 `claude --remote "your task"` 启动云会话。Claude 从 GitHub 克隆你的仓库（先推送本地提交），自主执行提示，完成后可以打开 PR。使用多个 `--remote` 调用并行运行任务。

`/teleport`（别名 `/tp`）将云会话拉回到你的本地终端 —— 它获取分支、加载完整对话历史，让你在本地继续。反方向：`--remote` 将工作发送到云端。它们一起创建了本地和云端执行之间的无缝循环。

`/autofix-pr` 生成一个监视你当前 PR 的云会话。当 CI 失败或审查者留下评论时，Claude 调查并推送修复。传递提示来缩小其范围：`/autofix-pr only fix lint and type errors`。需要在仓库上安装 Claude GitHub App。

```
# Plan locally, execute in the cloud
claude --permission-mode plan
# ... finalize plan, commit, push ...
claude --remote "Execute the migration plan in docs/migration-plan.md"
# Pull the cloud session back when done
/teleport
```

云会话包括标准运行时（Node.js、Python、Go、Rust、Java、Ruby、Docker、PostgreSQL），最多 16 GB RAM，以及可配置的网络访问级别。仓库级别的配置（CLAUDE.md、settings、MCP servers、skills）会自动携带。用户级别的设置（~/.claude/）不会 —— 将项目配置提交到仓库。

## PR URL 自定义

`settings.json` 中的 `prUrlTemplate` 设置将页脚 PR 徽章指向自定义代码审查 URL 而不是默认的 GitHub 链接。这对使用 GitLab、Bitbucket 或内部审查工具的团队有用：

```
{
  "prUrlTemplate": "https://gitlab.example.com/org/repo/-/merge_requests/{{pr_number}}"
}
```

## Worktree 配置

Git worktree 让你同时检出多个分支而无需 stash 或切换分支。`claude --worktree ` 创建一个链接到 `/<worktree-name>` 的新 worktree。`worktree.baseRef` 设置（v2.1.133 新增）控制创建 worktree 时从哪个 ref 分支。将 `baseRef` 设置为 `head`（本地 `HEAD`，默认）或 `fresh`（`origin/<default-branch>` —— 从默认远程 ref 分支）：

```
{
  "worktree": {
    "baseRef": "head"
  }
}
```

设置 `head` 会在新 worktree 中保留未推送的本地提交。这影响 `--worktree`、`EnterWorktree` 和 Agent 隔离 worktree。

## 更多高级功能

Claude Code 的高级工具包还有更多。后台任务让长时间运行的工作在你继续聊天的同时继续。定时任务支持 `/loop` 用于会话范围的定期检查，`/schedule` 用于云端的定时工作。会话工具如 `/resume`、`/rename` 和 `/teleport` 让你在本地 CLI、浏览器和桌面应用之间轻松移动。

还有面向日常使用的平台功能：使用 `/voice` 进行语音听写、使用 `--chrome` 进行 Chrome 集成、通过 `/remote-control` 进行远程控制、`/powerup` 交互式功能发现课程、持久任务列表以及使用 `claude --worktree` 的 git worktree 工作流。它们都共享相同的权限系统，因此高级使用主要是将正确的模式与正确的功能面组合。
