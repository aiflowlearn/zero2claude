# 实战任务 4.1: 创建 subagent

## 目标
定义一个专门的 code review subagent。

## 操作
创建文件 `.claude/agents/security-reviewer.md`：
```yaml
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

For each finding, provide: severity (Critical/High/Medium/Low), location (file:line), description, and a concrete fix.
```

验证文件已创建：
```bash
ls -la .claude/agents/security-reviewer.md
cat .claude/agents/security-reviewer.md
```

## 完成标准
`.claude/agents/security-reviewer.md` 文件存在且包含正确的 frontmatter（name、description、tools）。理解 Claude Code 的自定义 subagent 通过 `.claude/agents/*.md` 文件定义，Claude Code 在交互会话中会自动发现并可以使用这些 agent。每个 subagent 有自己的上下文窗口和工具权限。
# 实战任务 4.2: 用 subagent 做 code review

## 目标
让专门的 agent 执行代码审查。

## 操作
在 Claude Code 中输入：
```
用 security-reviewer agent 审查 src/auth.ts（如果文件不存在，审查项目中任何涉及认证的代码）
```

## 完成标准
security-reviewer agent 输出审查报告，包含 severity、location 和 fix 建议。理解 subagent 用隔离上下文执行专项任务。
# 实战任务 4.3: 进入 Planning mode

## 目标
让 Claude 先做规划再执行，避免"还没理解问题就开始写代码"。

## 操作
方式一：按 `Shift+Tab` 切换到 plan 模式。

方式二：输入：
```
/plan 重构用户模块，把 session 认证改为 JWT
```

Claude 会先研究代码库，然后输出一份详细计划。你可以审查计划，修改后再让它执行。

## 完成标准
Claude 输出实施计划并等待你的确认，而不是直接开始改代码。理解 plan 模式适合复杂决策和大规模重构。
# 实战任务 4.4: 用 /sandbox 隔离运行

## 目标
启用沙箱模式，限制 Claude 的文件和网络访问。

## 操作
在 Claude Code 中输入：
```
/sandbox
```

启用后，Claude 只能访问你批准的路径和网络规则。

配置沙箱规则（在 settings.json 中）：
```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"]
    }
  }
}
```

## 完成标准
沙箱模式启用。理解沙箱适合在不受信任的代码上运行 Claude，或需要严格边界的场景。
# 实战任务 4.5: 用 claude -p 非交互运行

## 目标
在脚本和 CI/CD 中使用 Claude Code。

## 操作
在终端中执行（不是在 Claude Code 会话内）：
```bash
echo "请 review src/main.ts 的安全性" | claude -p "review this file for security issues" --output-format json
```

也可以用于批量操作：
```bash
claude -p "为 src/ 目录下所有公共函数添加 JSDoc 注释" --permission-mode bypassPermissions
```

## 完成标准
stdout 输出 Claude 的 review 结果（JSON 格式）。理解 claude -p 是 CI/CD 集成的基础，结合 --output-format json 可以结构化解析输出。
