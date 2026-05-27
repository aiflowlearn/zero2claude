# 实战任务 3.1: 创建自定义 skill

## 目标
创建一个可复用的 code review skill。

## 操作
在项目中创建目录和文件：
```bash
mkdir -p .claude/skills/review
```

创建 `.claude/skills/review/SKILL.md`：
```yaml
---
name: review
description: Review code changes for quality, security, and best practices. Use when the user mentions review, code quality, or audit.
---

Review the following code changes. Focus on:
1. Security vulnerabilities
2. Code quality and readability
3. Best practices for the project's tech stack

For each finding, provide: severity, location, description, and a concrete fix.
```

## 完成标准
在 Claude Code 中输入 `/`，命令列表中出现 `/review`。
# 实战任务 3.2: 用 !command 注入动态上下文

## 目标
让 skill 在调用时获取实时的 git diff 数据。

## 操作
编辑 `.claude/skills/review/SKILL.md`，添加动态上下文：
```yaml
---
name: review
description: Review code changes for quality and security.
---

## PR 上下文
- Diff: !`git diff HEAD`
- Changed files: !`git diff --name-only`

Review these changes. For each finding, provide: severity, location, description, and fix.
```

调用这个 skill：
```
/review
```

## 完成标准
调用 `/review` 时，Claude 能读取到当前的 git diff 输出作为 review 上下文。
# 实战任务 3.3: 创建 PostToolUse hook 自动格式化

## 目标
让 Claude 每次写文件后自动运行格式化工具。

## 操作
在 `.claude/settings.json` 中添加 hooks 配置：
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo \"$CLAUDE_TOOL_INPUT\" | python3 -c \"import sys,json; print(json.load(sys.stdin).get('file_path',''))\") && case \"$FILE\" in *.ts|*.tsx|*.js) npx prettier --write \"$FILE\" 2>/dev/null ;; *.py) python3 -m black \"$FILE\" 2>/dev/null ;; esac; exit 0"
          }
        ]
      }
    ]
  }
}
```

然后让 Claude 创建或修改一个文件，观察格式化是否自动触发。

## 完成标准
Claude 写文件后，代码被自动格式化。
# 实战任务 3.4: 创建 PreToolUse hook 安全扫描

## 目标
拦截危险命令，防止误操作。

## 操作
在 `.claude/settings.json` 的 hooks 中添加 PreToolUse 配置：
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "INPUT=$(cat) && COMMAND=$(echo \"$INPUT\" | python3 -c \"import sys,json; print(json.load(sys.stdin).get('tool_input',{}).get('command',''))\") && if echo \"$COMMAND\" | grep -qE 'rm -rf /|drop database|DROP TABLE'; then echo \"Blocked: dangerous command detected\" >&2; exit 2; fi; exit 0",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

尝试让 Claude 执行一个被拦截的命令（如 `rm -rf /tmp/test`），观察阻断效果。

## 完成标准
执行危险命令时被 hook 拦截并阻断，Claude 显示错误消息。
# 实战任务 3.5: 添加 MCP server

## 目标
连接外部服务，让 Claude 实时获取数据。

## 操作
在终端中执行（不是在 Claude Code 会话内）：
```bash
claude mcp add --transport stdio github -- npx @modelcontextprotocol/server-github
```

验证连接：
```bash
claude mcp list
```

## 完成标准
`claude mcp list` 显示 github server。理解 MCP 让 Claude 连接外部服务获取实时数据。
# 实战任务 3.6: 用 MCP 查询 GitHub PR

## 目标
通过 MCP 用自然语言查询 GitHub 数据。

## 操作
在 Claude Code 中输入：
```
列出当前仓库所有超过 3 天未 review 的 PR
```

也可以尝试：
```
创建一个 issue，标题是"修复登录超时问题"，优先级 medium
```

## 完成标准
Claude 通过 MCP 连接到 GitHub 并返回真实的 PR 列表或创建 issue。理解 MCP 把外部服务变成了 Claude 的能力。
