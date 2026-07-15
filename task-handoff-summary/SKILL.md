---
name: task-handoff-summary
description: Generate a concise, evidence-based handoff summary for continuing the current Codex task in a fresh task. Use when context usage is high, work is moving to a new task, or the user asks for a task handoff, continuation summary, or next-task prompt.
---

# 任务交接摘要

为当前任务生成可直接粘贴到新任务的交接内容。目标是降低新任务的上下文负担，同时保留继续工作所需的事实、决策和下一步。

## 工作方式

1. 从当前对话提取目标、约束、已完成工作、决定、风险和未完成事项。
2. 需要确认代码或文件状态时，只检查与当前任务直接相关的工作区内容，例如 `git status`、`git diff`、已运行命令的结果或指定文件；不要做无关扫描。
3. 只陈述已知或已验证的事实。将推测、未验证项和阻塞项明确标记。
4. 不实施新的功能或修改文件；本 Skill 的产物仅是交接摘要。
5. 不要求用户重复已有信息。信息确实缺失且会改变后续工作方向时，写入“待确认”而不是猜测。

## 输出格式

严格使用以下中文 Markdown 模板。没有内容的栏目写“无”或删除该条，不要填充空话。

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
