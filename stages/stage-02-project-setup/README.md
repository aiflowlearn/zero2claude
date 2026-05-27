# 为项目配置 Claude Code

让 Claude Code 在项目上良好工作大约需要十分钟的设置时间。回报是 Claude 从第一条消息就能理解你的约定，拥有执行有用工作的正确权限，并且对团队中每个人行为一致。本模块按顺序介绍设置步骤。

## 初始化项目记忆

从 `/init` 开始。Claude 扫描你的代码库——读取 `package.json`、已有文档、目录结构——并生成一个 `CLAUDE.md`，捕获你的技术栈、关键命令和初始约定。立即将此文件提交到 git，这样队友就能获得相同的上下文。

一份好的 `CLAUDE.md` 简洁而具体。目标是每个文件控制在 200 行以内。每一行都应该与几乎所有会话相关——如果某条内容只与某个功能相关，请将其放入路径范围的规则文件中。最有价值的部分包括：技术栈和版本、开发命令（install、test、build、lint）、不那么显而易见的命名约定，以及会让新开发者踩坑的已知陷阱。

```
# Project: Payment Service

## Stack

- Node.js 20, TypeScript 5, PostgreSQL 15
- Express for API, Prisma for ORM, Jest for tests

## Commands

- `npm run dev` -- start with hot reload
- `npm test` -- run test suite
- `npm run migrate` -- apply pending migrations
- `npm run lint` -- ESLint + Prettier check

## Conventions

- All monetary values stored as integers (cents)
- Use `Result<T, E>` pattern for error handling, never throw in service layer
- Database columns: snake_case; TypeScript: camelCase
```

## 配置权限

Claude Code 在一个权限系统内运行，该系统控制它可以在不询问的情况下使用哪些工具。默认模式要求对大多数文件写入和所有 bash 命令进行审批。在活跃开发中，你需要预批准常见操作。

使用 `/permissions` 打开权限管理器。为 Claude 会反复使用的命令添加模式。使用 `Bash(git *)` 允许所有 git 命令，`Bash(npm *)` 允许 npm，或 `Bash(npx jest *)` 允许特定工具。文件操作可以限定到特定路径。

设置文件在项目级别和用户级别控制权限。`.claude/settings.json` 提交到 git 供团队使用。`.claude/settings.local.json` 被 git 忽略，用于个人覆盖：

```json
{
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(npm *)",
      "Bash(npx *)",
      "Read(**/*)",
      "Write(src/**/*)",
      "Edit(src/**/*)"
    ]
  }
}
```

对于敏感操作（如生产部署），保持需要审批，或在 skills 上使用 `disable-model-invocation: true`，这样 Claude 永远不会自动触发它们。

## 设置与环境

设置遵循官方优先级模型。从最高到最低优先级依次为：托管设置、当前会话的命令行参数、`.claude/settings.local.json`、`.claude/settings.json` 和 `~/.claude/settings.json`。注意本地设置（`.claude/settings.local.json`）会覆盖项目设置——个人偏好优先于团队配置，只有托管设置和命令行参数会覆盖本地设置。托管交付可以使用平台策略文件或托管配置目录，但这些是顶层托管层的实现细节，而非独立的日常使用范围。

除了权限之外，有用的设置还包括 `env`（用于设置每次会话中应存在的环境变量）、`agent`（用于设置自定义默认代理）和 `claudeMdExcludes`（用于在 monorepo 中过滤不相关的记忆文件）。你还可以设置默认模型和 effort 级别：

```json
{
  "model": "claude-sonnet-4-6",
  "env": {
    "NODE_ENV": "development",
    "LOG_LEVEL": "debug"
  }
}
```

将 `.claude/settings.local.json` 添加到 `.gitignore`，使个人覆盖保持个人化。通过 git 与团队共享 `.claude/settings.json`、`CLAUDE.md`、`.claude/rules/`、`.claude/skills/`，以及可选的 `.claude/agents/`。这样队友就能获得相同的共享项目指令和项目范围的扩展，而个人设置和自动记忆则保留在每台机器本地。
# 命令深入

你已经了解了基本的斜杠命令。本模块介绍经验丰富的 Claude Code 用户在初始工作流程跑通后会使用的命令——上下文管理、会话工具、内置 skills，以及加速一切的键盘快捷键。

## 上下文与会话管理

每个 Claude Code 会话都有一个上下文窗口。`/context` 将其可视化为彩色网格——绿色表示可用，黄色表示接近满载，红色表示几乎耗尽。当上下文变长时，`/compact` 压缩对话。传入聚焦指令以保留重要内容：`/compact focus on the database migration plan`。

`/branch` 从当前点创建一个并行对话，让你可以同时探索两种方案。`/rewind` 回滚到更早的时间点——当 Claude 走了错误方向时很有用。它还可以选择性地回退文件更改，同时充当对话和代码的撤销操作。

会话恢复使长时间工作成为可能。`/rename my-feature` 用可读的名称保存当前会话。`/resume my-feature` 稍后带着完整上下文恢复该会话。使用 `/export` 将会话导出到文件或剪贴板，用于分享或归档。

```
/context
/compact focus on the auth refactor
/branch
/rename auth-refactor-v2
/export auth-refactor-v2.md
```

## 内置 Skills

Claude Code 附带作为命令工作的内置 skills。这些无需安装即可使用。

`/simplify` 审查最近更改的文件以检查代码质量，生成并行的审查代理来关注不同方面。`/batch <instruction>` 用于跨多个文件的大规模更改——它规划工作，使用隔离的 git worktree，并可以协调验证和面向 PR 的后续操作。`/loop 5m check deploy status` 按间隔重复运行提示，适用于轮询长时间运行的操作。

`/debug` 启用详细日志记录以帮助诊断 Claude 行为或工具使用的问题。`/claude-api` 加载项目所用语言的 Anthropic SDK 参考——当检测到 `@anthropic-ai/sdk` 或 Python `anthropic` 包的导入时会自动激活。

```
/simplify
/batch add JSDoc comments to all public functions in src/
/loop 2m check if the build finished
/debug
```

## 快速模式

快速模式使 Claude Opus 4.6 的速度提高约 2.5 倍，但 token 成本更高。使用的是相同的模型和相同的质量——只是针对更低延迟进行了优化。在任何会话中使用 `/fast` 切换。启用后，提示栏旁边会出现一个闪电图标。

```
/fast          # toggle on/off
/fast on       # explicitly enable
/fast off      # explicitly disable
```

如果你使用的是其他模型，快速模式会自动切换到 Opus 4.6。关闭快速模式后，你仍然停留在 Opus 4.6——使用 `/model` 切换模型。

快速模式和 effort 级别是独立的速度控制杆。`/fast` 降低延迟而不改变质量。`/effort low` 减少思考时间，这可能会降低复杂任务的质量。在简单工作上同时使用两者以获得最大速度：

```
/fast
/effort low
```

当达到快速模式速率限制时，会自动回退到标准 Opus 4.6 速度（图标变灰），并在冷却期到期后重新启用。快速模式需要账户启用额外用量，并且在 Bedrock、Vertex AI 或 Foundry 上不可用。企业管理员可以通过托管设置控制可用性。

## 键盘快捷键和高级功能

`Shift+Tab` 在权限模式之间循环。官方顺序是 `default`、`acceptEdits`、`plan`，然后是可选模式（如 `bypassPermissions` 或 `auto`），前提是你的环境已启用这些模式。这是切换到 plan mode 处理复杂任务以及之后切换回来的最快方式。

`Option+T`（macOS）或 `Alt+T` 切换扩展思考——Claude 在响应前花更多时间推理。使用 `/effort` 设置推理深度：`auto`、`low`、`medium`、`high` 或 `max`（如支持）。`max` 仅适用于当前会话且需要 Opus 4.6。`Ctrl+O` 进入详细模式，可以看到工具调用和思考步骤的实时过程。

`/btw your question` 提出一个附带问题，不会将其添加到对话历史中——适用于检查某个事实或询问语法而不污染上下文。`Ctrl+B` 将正在运行的 bash 命令和代理置于后台，这样你可以在它们继续工作的同时给 Claude 另一条指令。如果你需要终止所有后台代理，官方快捷键是 `Ctrl+X Ctrl+K`。

`/diff` 命令为未提交的更改打开交互式 diff 查看器——当你想在提交前审查 Claude 所做的工作时，比阅读原始 git 输出更好。`/insights` 生成包含完成内容统计的会话分析报告。

```
# Toggle to plan mode, then back
Shift+Tab
Shift+Tab

/effort high
/btw what's the difference between async and defer on script tags?
```
