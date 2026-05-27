# Workflows 和自动化

用 Claude Code 构建 CI/CD 集成、定时任务和多步骤自动化 Workflows。

当你把 Claude Code 接入自动化基础设施时，它就从交互式助手变成了团队中的主动成员。本模块涵盖 CI/CD 集成、定时任务、GitHub Actions 集成，以及构建可靠多步骤 Workflows 的模式。

## 使用 Programmatic Runs 进行 CI/CD 集成

`claude -p` 标志是 CI/CD 集成的基础。它以非交互方式运行 Claude，发送一个 prompt，并将结果返回到 stdout。结合 `--output-format json` 进行结构化解析，`--permission-mode bypassPermissions` 实现完全自动化运行（无需审批提示），以及 `--max-turns` 限制执行时间。

一个常见的模式是将 Claude 作为 PR review 流程的一部分运行。将其配置为 GitHub Actions 步骤：

```
- name: Claude Code Review
  run: |
    DIFF=$(git diff origin/main...HEAD)
    REVIEW=$(echo "$DIFF" | claude -p "Review these changes. Output JSON with fields: summary, critical_issues, suggestions" \
      --output-format json \
      --permission-mode bypassPermissions)
    echo "$REVIEW" | jq '.critical_issues[]' >> $GITHUB_STEP_SUMMARY
```

对于一次性自动化，Claude 可以为新代码生成测试、在 API 变更时更新文档、运行 linter 并自动修复问题，或检查安全漏洞。使用 `--no-session-persistence` 避免保存 session，需要最干净的脚本输出时考虑 `--bare`。

`/install-github-app` 命令设置官方 GitHub 集成，允许 Claude 响应 PR 评论和 issue 中的 `@claude` 提及。它在沙箱环境中运行 Claude，可以访问 PR 上下文。

对于自主 PR 监控，`/autofix-pr` 会启动一个 Claude Code 网页端 session 来监视你当前分支的 PR。当 CI 失败或 reviewer 留下评论时，Claude 会调查并推送修复。传入 prompt 来缩小范围：`/autofix-pr only fix lint and type errors`。它需要在仓库上安装 Claude GitHub App，并可以访问 Claude Code 网页端。

## 定时任务和后台自动化

Claude Code 支持多种调度模式。`/loop` 创建 session 级别的周期性检查，在 Claude Code 运行期间生效。`/schedule` 是云定时任务的对话入口，独立于本地终端持久存在——每次运行会全新克隆你的仓库，自主执行，并可以推送分支或创建 PR。通过 `/schedule`、claude.ai 的网页 UI 或桌面应用创建任务。频率选项包括每小时、每天、工作日和每周，通过 `/schedule update` 可使用自定义 cron 表达式（最小间隔：1 小时）。用它们来监控服务、生成报告或执行定期维护：

```
# Check build status every 5 minutes
/loop 5m check if the build succeeded and summarize any failures

# One-time scheduled task
/schedule "run a full security audit at 2am"
```

在 frontmatter 中设置 `background: true` 的后台 subagents 不会阻塞主对话。这使得你可以启动一个长时间分析，继续其他工作，并在完成时收到通知。如果你需要围绕后续工作做自动化，可以在其预期上下文中使用官方文档中的 task 和 team hook 事件：`TaskCompleted` 用于任务状态变更，`TeammateIdle` 用于即将空闲的 agent team 成员。

```
{
  "hooks": {
    "TaskCompleted": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -X POST $SLACK_WEBHOOK -d '{\"text\": \"Task completed: $TASK_NAME\"}'"
          }
        ]
      }
    ]
  }
}
```

对于跨越多个 session 的长期研究，可恢复 agent 和常规 memory workflows 是更安全的心智模型：让 agent 将发现写入 memory 或项目文档，然后在需要时恢复 agent 或 session。

## 多步骤 Workflow 模式

最可靠的 Workflows 将 skills、hooks 和 subagents 组合成一个管道，每个步骤都有明确的输入、输出和错误处理。

"开发并验证"模式将一个 `Stop` prompt hook（用于检查完成标准）与一个实现 skill 配对。当 Claude 停止时，hook 评估是否满足所有需求。如果没有，它会告诉 Claude 缺少什么，Claude 继续工作：

```
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check: 1) Were all files in the spec modified? 2) Do tests pass? 3) Is the implementation complete per the requirements? If anything is incomplete, explain what remains.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

"并行 review"模式使用 Agent Teams 让多个专家同时 review。一个 agent 检查安全性，另一个检查性能，另一个检查测试覆盖率。team lead 将他们的发现综合成一份报告。

对于跨代码库修改大量文件的任务，`/batch <instruction>` 会规划工作，将任务分配到隔离 git worktree 中的后台 agent，专为大规模重构或重复性变更设计。根据 workflow 的不同，它还可以运行验证步骤并帮助为结果创建 PR。

Git worktrees（subagent 上的 `isolation: worktree`）对于实验性工作也很有用。agent 在隔离分支中进行更改，完成时返回 worktree 路径，你可以 review 或丢弃而不影响工作树。
# Plugins

构建和分发将 skills、agents、hooks、MCP servers 和 LSP 支持打包为可安装包的 Plugins。

Plugins 是 Claude Code 中最高层的扩展机制。它们将 skills、subagents、hooks、MCP servers 和 LSP 配置打包为一个可安装包。团队安装一个 plugin 就能立即获得所有配置——无需为每个组件手动设置。本模块涵盖 plugin 结构、manifest 格式、分发机制，以及如何构建你自己的 plugin。

## Plugin 架构

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Required manifest
├── skills/               # SKILL.md files
│   └── my-skill/
│       └── SKILL.md
├── agents/               # Subagent definitions
│   └── specialist.md
├── commands/             # Legacy command files (also work)
│   └── my-command.md
├── hooks/
│   └── hooks.json        # Plugin-scoped hooks
├── .mcp.json             # MCP server configs
├── .lsp.json             # LSP server configs
├── settings.json         # Default settings
└── bin/
    └── helper.sh
```

Manifest 标识 plugin 及其元数据：

```
{
  "name": "pr-review",
  "description": "Complete PR review workflow with security and test coverage checks",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  },
  "repository": "https://github.com/you/pr-review",
  "license": "MIT"
}
```

Plugin 命令和 plugin 提供的 skills 使用 `plugin-name:command-name` 命名空间来避免与项目级配置冲突。使用完整的命名空间形式调用它们，例如 `/pr-review:check-security`。

## Manifest 功能

Manifest 支持多个强大的字段来配置 plugin 行为。`userConfig` 声明用户可配置的选项。标记为 `sensitive: true` 的字段存储在系统 keychain 中而非明文 settings：

```
{
  "name": "my-plugin",
  "version": "1.0.0",
  "userConfig": {
    "apiKey": {
      "description": "API key for the integration",
      "sensitive": true
    },
    "region": {
      "description": "Deployment region",
      "default": "us-east-1"
    }
  }
}
```

```
{
  "hooks": {
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node ${CLAUDE_PLUGIN_ROOT}/bin/audit.js"
          }
        ]
      }
    ]
  }
}
```

LSP 支持添加实时 Language Server Protocol 集成。在 plugin 根目录放置 `.lsp.json` 来配置 language servers，提供即时诊断、跳转到定义和符号搜索：

```
{
  "typescript": {
    "command": "typescript-language-server",
    "args": ["--stdio"],
    "extensionToLanguage": {
      ".ts": "typescript",
      ".tsx": "typescriptreact"
    }
  }
}
```

## 分发和开发

使用 `--plugin-dir` 标志在分发前本地测试 plugin。它仅为该 session 加载 plugin——无需安装：

```
claude --plugin-dir ./my-plugin
# Test multiple plugins simultaneously:
claude --plugin-dir ./my-plugin --plugin-dir ./another-plugin
```

在开发期间使用 `/reload-plugins` 热重载 plugin 文件，无需重启 session。它会即时重新读取所有 manifest、skills、agents、hooks 和 MCP 配置。

Plugin 分发遵循 marketplace 模式。官方 Anthropic marketplace 是 `claude-plugins-official`。使用 `/plugin marketplace add owner/repo-name` 添加额外的 marketplace。使用 `/plugin install plugin-name` 或 `claude plugin install plugin-name@marketplace` 安装 plugins：

```
# Install from official marketplace
/plugin install pr-review

# Install from GitHub
/plugin install github:username/my-plugin

# Install from local path (for testing)
/plugin install ./path/to/plugin
```

对于企业环境，`managed-mcp.json` 控制 plugins 可以使用哪些 MCP servers。托管策略中的 `deniedPlugins`、`enabledPlugins`、`extraKnownMarketplaces` 和 `strictKnownMarketplaces` settings 控制整个组织允许哪些 plugins 和 marketplaces。Plugin subagents 具有受限的 frontmatter——它们不能定义 `hooks`、`mcpServers` 或 `permissionMode`，以防止权限提升。

实用的生命周期命令包括 `claude plugin list`、`claude plugin enable`、`claude plugin disable`、`claude plugin uninstall` 和 `claude plugin validate`。Marketplace 可以从 GitHub、git URL、本地路径、npm 或其他支持的包源获取 plugins。

内联 plugin 模式（v2.1.80+ 中的 `source: 'settings'`）允许你直接在 settings 文件中嵌入 plugin 定义，无需单独的仓库。这对不值得建完整 git 仓库的小型团队内部工具很有用：

```
{
  "pluginMarketplaces": [
    {
      "name": "internal-tools",
      "source": "settings",
      "plugins": [
        {
          "name": "code-standards",
          "source": "./local-plugins/code-standards"
        }
      ]
    }
  ]
}
```
