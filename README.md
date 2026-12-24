# Agent Toolkit

Skills for coding agents, in one plugin that works in many harnesses.

- **Router**: `mksit` selects the skill that fits your task and follows it. Add an action to choose directly, for example `/mksit:mksit review`.
- **EGM**: Google's [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) (Apache-2.0), copied from commit `4022150` with local changes. The `egm-*` skills draft a design, review it with fresh subagents, and build it stage by stage.
- **Personal skills**: `setup` chooses the model for each subagent role. `pardon` restates the last message in plain language. `prove` checks that a change really works (adapted from [pstack](https://github.com/mksit/pstack), MIT); `swarm` and `egm-lite` use it. `swarm` follows the four phases of pstack's `swarm`, with or without a design. Its workflow file, a list of tasks with one agent each and a flowchart, follows the workflow format of [Hya](https://github.com/chrono-foundry/hya).

## Install

### Claude Code

```sh
claude plugin marketplace add mksit/agent-toolkit
claude plugin install mksit@agent-toolkit
```

### Codex CLI

```sh
codex plugin marketplace add mksit/agent-toolkit
codex plugin add mksit@agent-toolkit
```

### Antigravity

```sh
agy plugin install https://github.com/mksit/agent-toolkit
```

The [install guide](docs/harnesses.md#install) covers the other harnesses.

## Set up models

Run `/setup` (`/mksit:setup` in Claude Code). It proposes a model for each subagent role and writes your choices to `~/.agents/models.md`. All skills and harnesses read this one file. Each line is `<role>: <harness> = <model> <effort>`, with more harnesses after a comma:

```text
design critique: claude = fable medium
code and plan review: claude = opus high
coordination: claude = fable medium
text review: claude = sonnet high
research: claude = sonnet high
implementation: claude = sonnet high
hard implementation: claude = opus high
```

The file is optional. A role with no line, or with no value for your harness, uses the session's model.

## Try your first design

1. `/egm-brainstorm` turns an idea into a brief.
2. `/egm-draft` turns the brief into a design.
3. `/egm-review` reviews the design with fresh subagents and asks for your approval.
4. `/swarm` builds the approved design.

In Claude Code and Antigravity, add the `/mksit:` prefix, for example `/mksit:egm-draft` and `/mksit:pardon`. In Codex, select the skill in the `$` menu.

## Add a skill

Create `skills/<name>/SKILL.md`. Every harness reads that folder, so no other file changes. For a skill that only the user starts, set `disable-model-invocation: true` in `SKILL.md` and `allow_implicit_invocation: false` under `policy` in `agents/openai.yaml`.
