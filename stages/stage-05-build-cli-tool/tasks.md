# 实战任务 5.1: 用 Claude Code 创建 CLI TODO 工具

## 目标
综合运用前 4 个模块学到的知识，用 Claude Code 从零创建一个可运行的 CLI 工具。

## 操作

### 第一步：创建项目目录

```bash
mkdir -p ~/todo-cli && cd ~/todo-cli
```

### 第二步：启动 Claude Code 并提出需求

```bash
claude
```

输入以下需求：

```
帮我用 Node.js 创建一个 CLI TODO 工具，保存为当前目录下的 todo.js。要求：
1. 支持 add "任务内容" 添加任务
2. 支持 list 列出所有任务
3. 支持 done <id> 标记完成
4. 支持 delete <id> 删除任务
5. 数据存储在本地 JSON 文件中
6. 不使用任何外部依赖，只用 Node.js 内置模块
```

Claude 会为你创建 `todo.js` 文件。过程中它可能会请求确认，审查它的计划后批准。

### 第三步：退出 Claude Code

确认 Claude 已经创建好 `todo.js` 后，输入以下命令退出：

```
/exit
```

或者按 `Ctrl + C` 退出。

### 第四步：运行测试

退回到终端后，在 `~/todo-cli` 目录下运行以下命令验证工具是否正常工作：

```bash
node todo.js add "买菜"
node todo.js add "写代码"
node todo.js list
node todo.js done 1
node todo.js list
```

## 完成标准
所有命令正常执行，list 输出包含添加的任务。
# 实战任务 5.2: 用 /plan 规划后执行

## 目标
用 Planning mode 为已有的 TODO 工具规划新功能。

## 操作
在上一任务的 TODO 工具项目中，输入：

```
/plan 给 TODO 工具添加优先级和截止日期功能
```

Claude 会先研究现有代码，然后输出实施计划。审查计划内容：

- 是否与现有代码结构兼容
- 是否保留了已实现的功能
- 是否有合理的测试方案

确认计划后让 Claude 执行。

## 完成标准
Claude 先输出计划等你确认，确认后执行。完成后可以运行：

```bash
node index.js add "紧急会议" --priority high --due 2026-05-30
node index.js list
```

新功能正常工作。
# 实战任务 5.3: 用 subagent review 自己的项目

## 目标
用之前创建的 security-reviewer agent 审查自己构建的 TODO 工具。

## 操作
在 Claude Code 中输入：

```
用 security-reviewer agent 审查 TODO 工具的全部代码
```

如果 security-reviewer agent 未配置，也可以用自然语言：

```
请审查这个项目中所有代码的安全性、代码质量和最佳实践
```

## 完成标准
输出完整的审查报告。包含发现的问题、严重程度和修复建议。这是课程的最后一个任务——你已经完整体验了从安装 Claude Code 到用它构建并审查一个真实项目的全过程。
