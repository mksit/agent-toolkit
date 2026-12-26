---
name: swarm
license: Apache-2.0
disable-model-invocation: true
description: >-
  Fans a design or any other request out to parallel agents in four phases:
  frame it as a workflow of tasks, fan out, aggregate with one check and one
  commit per task, and report. Use to build a design, to resume one that is
  partly built, or for parallel coverage, races, and exploration.
metadata:
  logo: assets/icon.svg
---

# Swarm

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. Stop and report if unreadable.
In Claude Code or Cowork, read `${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

**Input:** a design document, the issue that holds a design, or any request.

Open a todo list with one entry per phase before launching anything: Frame, Fan
out, Aggregate, Report.

Running this skill approves its code changes, its local commits, and comments on
the design issue. It does not approve a push, a pull request, a merge, a new
issue, or any other change to an issue.

## The design issue

`egm-review` creates it. It is the input, or the `Design issue:` line in the
design. If there is none, continue without it and say so.

After each task's commit, add one comment: the task, the commit, the command
and its result, and each `Design-Decision:` and `Unverified:` line. Also comment
when a task is blocked, and with the report of `review`. Never post a secret, a
local path, or a raw log. Do not edit the issue's text or close it.

## Phase A: Frame

1. State the done predicate and the artifact or report the swarm must return.
2. With a design, read all of it and the files its plan names. Without one, read
   the code the request needs.
3. Choose the shape. Partition into slices, race N workers on identical briefs,
   or mix both. For a race or mixed shape, declare `first pass`, `rank all`, or
   `best-of` before spawning.
4. Find the folder `designs/<name>/` in the main checkout's
   [artifact directory](../../docs/harnesses.md#artifact-directory). Use
   `workflow.md` in it if it exists. Otherwise write it, following the
   [example](references/workflow.md). Never commit a file from this folder.
   - A task is one agent's slice. Its `directive` says what to do. With a
     design, it names plan entries by number, and every entry is in exactly one
     task.
   - `agent` is `implementer` for a task that changes files, `fast-worker` for
     a small change that the directive specifies completely (a mechanical edit,
     boilerplate, a rename, a doc change), `scout` for a question that changes
     no file, and `reviewer` for the last task.
   - `model` holds the task's model as `id` and its effort as `reasoning`. Read
     *Agent Models* of
     [execution instructions](../../resources/execution_instructions.md) and
     `~/.agents/models.md` now, and copy the agent's values for your harness
     into each task. If the agent has none, leave `model` out. The user may
     change one task's `model` in the file.
   - Plan for width. Tasks joined by `&`, or with no arrow between them, run at
     the same time. An arrow means the second task needs what the first one
     makes. Two tasks with no path between them must not change the same file.
   - `verify.until` is one sentence that says when the task is done. Write a
     condition, not a command. The full suite and slow runs belong to the last
     task, `review`.
   - Do not record progress in the file. The commits hold it.
5. If tasks change code and you are on the default branch, create a branch.
6. **Show the workflow.** Before the first agent starts, your message to the
   user holds the flowchart in a `mermaid` code block, one line per task with
   its agent and model, and the path of the workflow file. The user reads the
   workflow from this message, so never skip it. Name the design issue, or say
   that there is none. Then begin. Do not wait.

## Phase B: Fan out

Take every task whose earlier tasks are done. A task is done when a commit
names it, or when this session holds its result. Spawn one agent for each, all
in one message, of the type its `agent` names (`mksit:implementer` in Claude Code),
and pass the `id` and `reasoning` of its `model` as the model and effort.
A task without `model` runs on the session's model. If your harness does not offer
that agent, or the agent lacks a tool it needs, use the general agent type and
tell it to read `agents/<agent>.md` of this plugin first. Give each agent that
writes its own git
worktree of the branch (`isolation: worktree` in Claude Code, otherwise
`git worktree add --detach`), or its own output path. If your harness has no
subagent tool, run the tasks yourself, one after another.

Every brief stands alone. Include the goal, scope, the task's directive or race
arm, the results of the tasks it needs, how to verify, and what to report.
Reports use `PASS`, `ISSUES`, or `BLOCKED` with evidence. Agents do not commit.

If an agent drops out, proceed without it and note it.

## Phase C: Aggregate

1. Compare each result with its task. Drop a result that lacks the evidence its
   brief names, and respawn that agent once. After a second miss, record a gap.
   A gap does not count as a pass. Do not paste raw agent dumps.
2. If the task changed code, apply its diff to the branch, remove the worktree,
   and verify the task yourself: run the narrowest command that shows its
   `verify.until` condition, such as one test file or one build target. The
   agent cannot pass its own task.
   Commit only that task's files. The message says what changed, the command
   you ran and its result, and ends with:

   ```text
   Workflow-Task: <task>
   ```

   With a design issue, add `Design: <issue>` above that line. Never put the
   path of the design or the workflow file in a commit message: those files
   are not committed.

3. Add the task's comment to [the design issue](#the-design-issue).
4. Report the task to the user in the chat, in this format. Leave out a line
   that has no content. Then continue. Do not wait for an answer.

   ```markdown
   ### Task `<task>`: <title> — PASS | ISSUES | BLOCKED

   **Goal:** <what the task was for>
   **Agent:** <agent>, <model> <reasoning>
   **Changes:**
   - <file or area>: <what changed>
   **Verify:** `<command>` → <result>, against "<verify.until>"
   **Decisions:** <each Design-Decision, with its reason>
   **Unverified / gaps:** <each check that did not run, and why>
   **Commit:** <short hash>
   **Next:** <the tasks that start now>
   ```

5. For a race, apply the selection rule declared up front.
6. Go back to Phase B while a task other than `review` is left.
7. In `review`, run the full checks once and follow
   [prove](../prove/SKILL.md) for the whole change. If code changed, give one
   fresh `reviewer` the design or request and the whole diff.
   Fix the valid findings as a task named `review-fix`, and run again only the
   checks that the fix can change.

### Decide and keep going

Work until `review` is done. Do not end your turn between tasks, and do not ask
the user to confirm a task, a choice, or a fix.

- **The design or request leaves a choice:** take the smallest option that
  meets its goals and follows the repository. Add
  `Design-Decision: <choice and reason>` to the commit message.
- **The design is wrong about a fact:** correct it where it is written. Fix the
  design file. If the repository holds the same wrong information (a doc, a
  comment, a name), fix it in the task's commit. Add
  `Design-Decision: <what was wrong and the correction>`. Never leave known
  wrong information and call it out of scope.
- **The plan leads to a problem:** the plan does not excuse it. Never work
  around a problem, or leave it, because the design or the workflow planned the
  work that way. Fix the problem at its cause, change the design file and the
  workflow to match, and add `Design-Decision: <the problem and the change>`.
- **A problem found outside a task** (a defect, wrong information, a check that
  already failed): do not call it out of scope. Add a task for it to the
  workflow and fix it before `review`. Put it in the report as open only when
  the fix changes the design's goals.
- **A task fails:** find the cause before the next attempt. Give a
  failed `fast-worker` task to `implementer`. Give the third attempt one step
  more `reasoning`. After three failures the task is blocked.
- **A check cannot run:** run the closest check that can. Commit with
  `Unverified: <check and reason>`.
- **A task is blocked:** save its diff beside the workflow file, undo only that
  diff, and run every task that does not need it.

Never weaken or skip a check, or change a test to match wrong code, to continue.

## Phase D: Report

Return one consolidated report in the chat: a result table, the commits by
task, issue one-liners, every decision you made, gaps or dropouts, the race rule when
used, and what is blocked or unverified.

To resume in any session, run this skill on the same input again. The workflow
file and the commits say which tasks are left.
