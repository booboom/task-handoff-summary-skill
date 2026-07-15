# Task Handoff Summary Skill

[English](README.en.md) | [简体中文](README.md)

A Codex skill that creates a structured, paste-ready handoff summary for the current task. Use it when the task context is approaching its limit, work needs to move to a fresh task, or the current progress needs to be captured clearly.

## The problem it solves

Long-running tasks accumulate conversation context. Continuing in a new task can preserve prior history and may not materially reduce context usage. This skill condenses the current task into verifiable handoff information, so a fresh task can start with less context while retaining the facts, decisions, and next actions needed to continue.

It does not modify project files, implement features, or make new decisions. Its only output is a handoff summary.

## When to use it

- Context usage is high, for example around 80%–90%.
- A milestone is complete and work should continue in a new task in the same project.
- You need to brief another person, another Codex task, or your future self.
- Development, debugging, refactoring, or review work needs its decisions, verification, and next steps recorded.

## Installation

Copy the skill directory into Codex's local skill directory:

```bash
git clone https://github.com/booboom/task-handoff-summary-skill.git
cp -R task-handoff-summary-skill/task-handoff-summary ~/.codex/skills/
```

You can also place `task-handoff-summary` under `CODEX_HOME/skills/`. When `CODEX_HOME` is not set, the default location is `~/.codex/skills/`.

Open a new Codex task or reopen Codex after installation so it can discover the skill.

## Usage

In the task you want to hand off, enter:

```text
$task-handoff-summary
```

The skill produces a Markdown summary. Copy the complete output, then:

1. Start a blank task in the same project or working directory.
2. Paste the summary, including the final starter prompt.
3. Have the new task verify the changed files and validation status before continuing.
4. Archive the original task after the milestone is complete. Archiving organizes tasks; it does not reduce context usage.

## Output sections

| Section | Purpose |
| --- | --- |
| Goal and scope | States the intended result and constraints. |
| Current status | Separates completed, in-progress, and unstarted work. |
| Key decisions and context | Preserves decisions, rationale, interfaces, and configuration. |
| Relevant files and changes | Points the next task to the files that matter. |
| Verification | Records checks that ran, their results, and anything not run. |
| Risks, blockers, and open questions | Explicitly distinguishes verified facts, inferences, and unknowns. |
| Recommended next steps | Lists the immediate continuation sequence. |
| Starter prompt for the new task | Supplies a direct instruction for the new task. |

## Reliability rules

- Include only information supported by the current conversation or workspace evidence.
- Never present an inference as a fact; mark unverified items clearly.
- Inspect only task-relevant material when verification is needed, such as `git status`, `git diff`, specific files, or results from commands already run.
- If the handoff summary conflicts with the workspace, the new task should treat the workspace as the source of truth and explain the discrepancy.

## Repository layout

```text
task-handoff-summary-skill/
├── README.md
├── README.en.md
└── task-handoff-summary/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

`SKILL.md` contains the skill instructions. `agents/openai.yaml` provides its Codex UI name, description, and default prompt. The README files remain at the repository root and are not loaded as skill instructions.

## Example

If a task completed an authentication flow but has not yet implemented the publishing page, the summary should name the authentication files changed, checks that passed, the untouched publishing work, and the first files the new task should inspect. The new task can continue from the summary and the current workspace without rereading the entire conversation.

## Limitations

- This is a handoff aid, not a full conversation backup. Keep the original task available when full history might be needed.
- It does not replace durable project guidance. Put rules that must always be followed in `AGENTS.md` or checked-in project documentation.
- Codex Memories are separate, selective, and asynchronous. This skill neither depends on nor replaces them.

## License

No license is currently specified. Add a `LICENSE` file before public reuse if you want to grant reuse or modification rights.
