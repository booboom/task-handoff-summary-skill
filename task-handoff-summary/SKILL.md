---
name: task-handoff-summary
description: Generate a concise, evidence-based handoff summary for continuing the current Codex task in a fresh task. Use when context usage is high, work is moving to a new task, or the user asks for a task handoff, continuation summary, or next-task prompt.
---

# Task Handoff Summary

Generate a paste-ready handoff for a fresh task. Preserve the facts, decisions, and next actions needed to continue work while reducing the new task's context burden.

## Workflow

1. Extract the goal, constraints, completed work, decisions, risks, and remaining work from the current conversation.
2. When file or code status needs confirmation, inspect only material directly relevant to the task, such as `git status`, `git diff`, named files, or results from commands already run. Do not perform unrelated scans.
3. State only known or verified facts. Clearly label inferences, unverified items, and blockers.
4. Do not implement features or modify files. Produce only the handoff summary.
5. Do not ask the user to repeat information already available in the task. When missing information would change the next task's direction, mark it as “待确认” instead of guessing.

## Output format

Use the following Markdown template exactly. Keep the template in Chinese. Write “无” for an empty section or omit an empty bullet; never add filler text.

```markdown
# 新任务交接摘要

## 目标与范围
- 要达成什么：
- 已确认的约束：

## 当前状态
- 已完成：
- 正在进行：
- 尚未开始：

## 关键决策与上下文
- 决策及原因：
- 重要约定／接口／配置：

## 相关文件与变更
- `路径`：作用或变更说明

## 验证情况
- 已运行：命令或检查 — 结果
- 未运行：原因

## 风险、阻塞与待确认
- [已验证 / 推测 / 待确认] 内容

## 建议的下一步
1. 可立即执行的下一步。
2. 后续步骤。

## 给新任务的启动提示
请基于以上交接继续完成任务。先检查“验证情况”和“相关文件与变更”，不要重复已完成工作；如发现交接内容与当前工作区不一致，以当前工作区为准，并说明差异。
```
