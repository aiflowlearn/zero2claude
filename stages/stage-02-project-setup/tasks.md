# 实战任务 2.1: 配置 /permissions

## 目标
预授权常用操作，减少重复确认。

## 操作
在 Claude Code 提示符中输入：
```
/permissions
```

添加以下权限规则：
- `Bash(git *)` — 允许所有 git 命令
- `Bash(npm *)` — 允许所有 npm 命令
- `Read(**/*)` — 允许读取所有文件

## 完成标准
`.claude/settings.json` 文件中包含 permissions.allow 规则。之后执行 git 和 npm 命令不再逐次确认。
# 实战任务 2.2: 编辑 settings.json

## 目标
通过配置文件设置默认模型和环境变量。

## 操作
创建或编辑 `.claude/settings.json`，添加：
```json
{
  "model": "claude-sonnet-4-6",
  "env": {
    "NODE_ENV": "development"
  }
}
```

在 Claude Code 中输入 `/config` 确认配置已加载。

## 完成标准
`/config` 显示新配置。理解 settings.json 的优先级：managed > 命令行 > settings.local.json > settings.json > 用户级 settings。
# 实战任务 2.3: 用 /branch 创建平行对话

## 目标
探索替代方案而不影响当前对话。

## 操作
在 Claude Code 提示符中输入：
```
/branch
```

在新的分支对话中尝试一个不同的方案。完成后可以回到原始对话继续。

## 完成标准
成功创建平行对话。理解 /branch 让你同时探索两个方案，不会互相干扰。
# 实战任务 2.4: 用 /rewind 回退

## 目标
撤销 Claude 的操作，回到之前的状态。

## 操作
让 Claude 做一次修改（比如添加一个文件），然后输入：
```
/rewind
```

## 完成标准
对话和代码回退到之前的状态。理解 /rewind 是"撤销"命令，可以同时回退对话和文件改动。
# 实战任务 2.5: 用 /rename + /resume 管理会话

## 目标
保存当前会话并在之后恢复。

## 操作
为当前会话命名：
```
/rename my-feature
```

退出 Claude Code（Ctrl+C 或输入 `/exit`），然后恢复会话：
```
claude --resume my-feature
```
或者在新的 Claude Code 会话中输入：
```
/resume my-feature
```

## 完成标准
恢复后的会话保留了之前的完整上下文。理解会话可以跨时间恢复，不需要从头开始。
# 实战任务 2.6: 用 /fast 切换快速模式

## 目标
体验快速模式，理解速度与成本的权衡。

## 操作
在 Claude Code 提示符中输入：
```
/fast
```

## 完成标准
提示栏出现闪电图标。快速模式使用 Opus 4.6 并提速约 2.5 倍，但 token 成本更高。再次输入 `/fast` 关闭。
# 实战任务 2.7: 用 Shift+Tab 切换权限模式

## 目标
快速切换 Claude Code 的操作权限级别。

## 操作
按下 `Shift+Tab` 键，观察底部的权限模式变化：
- `default` — 读操作自动，写操作需确认
- `acceptEdits` — 文件编辑自动批准
- `plan` — 只做研究和规划，不执行修改

## 完成标准
成功切换权限模式。理解不同模式适用于不同场景：日常开发用 default，大量编辑用 acceptEdits，复杂决策用 plan。
