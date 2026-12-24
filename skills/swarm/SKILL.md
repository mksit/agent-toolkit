---
name: swarm
license: Apache-2.0
disable-model-invocation: true
description: >-
  Fans a design or any other task out to parallel workers in four phases: frame
  it as stages in a workflow file, fan out, aggregate with one check and one
  commit per stage, and report. Use to build a design, to resume one that is
  partly built, or for parallel coverage, races, and exploration.
metadata:
  logo: assets/icon.svg
---

# Swarm

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. Stop and report if unreadable.
In Claude Code or Cowork, read `${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

**Input:** a design document, the issue that holds a design, or any task.

Open a todo list with one entry per phase before launching anything: Frame, Fan
out, Aggregate, Report.

Running this skill approves its code changes, its local commits, and comments on
the design issue. It does not approve a push, a pull request, a merge, a new
issue, or any other change to an issue.

## Phase A: Frame

1. State the done predicate and the artifact or report the swarm must return.
2. With a design, read all of it and the files its plan names. Without one, read
   the code the task needs.
3. Choose the shape. Partition into slices, race N workers on identical briefs,
   or mix both. For a race or mixed shape, declare `first pass`, `rank all`, or
   `best-of` before spawning.
4. Find the folder `designs/<name>/` in the main checkout's
   [artifact directory](../../docs/harnesses.md#artifact-directory). Use
   `workflow.md` in it if it exists. Otherwise write it, following the
   [example](references/workflow.md). Never commit a file from this folder.
   - A stage is one worker's slice. With a design, it points to plan entries by
     number, and every entry is in exactly one stage. Without one, it holds a
     one-line `task`.
   - Plan for width. Stages with no arrow between them run at the same time. An
     arrow means the second stage needs what the first one makes. Two stages
     with no path between them must not change the same file.
   - `role` is a role in *Model Roles* of
     [execution instructions](../../resources/execution_instructions.md).
   - `check` is the narrowest command that runs what the stage changes, such as
     one test file or one build target. The full suite and slow runs belong to
     the last stage, `review`.
   - Do not record progress in the file. The commits hold it.
5. If workers change code and you are on the default branch, create a branch.
6. Tell the user the workflow file and the stages left, then begin. Do not
   wait.

## Phase B: Fan out

Take every stage whose earlier stages are done. A stage is done when a commit
names it, or when this session holds its result. Spawn one worker for each, all
in one message, with the stage's role and your harness's general agent type
(`general-purpose` in Claude Code). Give each worker that writes its own git
worktree of the branch (`isolation: worktree` in Claude Code, otherwise
`git worktree add --detach`), or its own output path. If your harness has no
subagent tool, run the workers yourself, one after another.

Every brief stands alone. Include the goal, scope, exact stage or race arm, how
to verify, and what to report. Reports use `PASS`, `ISSUES`, or `BLOCKED` with
evidence. A worker that can prove a defect reports `ISSUES` and lists every
issue it can prove, not only the first. Workers do not commit.

If a worker drops out, proceed without it and note it.

## Phase C: Aggregate

1. Compare each result with its stage. Drop a result that lacks the evidence its
   brief names, and respawn that worker once. After a second miss, record a gap.
   A gap does not count as a pass. Do not paste raw worker dumps.
2. If the stage changed code, apply its diff to the branch, remove the worktree,
   and run the stage's `check` yourself. The worker cannot pass its own stage.
   Commit only that stage's files. The message says what changed and the check's
   result, and ends with:

   ```text
   Design: <issue, or the path of the design or the workflow file>
   Design-Stage: <stage>
   ```

3. With a design issue, add one comment for the stage: the commit, the check and
   its result. Do not edit the issue's text or close it. Never post a secret, a
   local path, or a raw log.
4. For a race, apply the selection rule declared up front.
5. Go back to Phase B while a stage other than `review` is left.
6. In `review`, run the full checks once and follow
   [prove](../prove/SKILL.md) for the whole change. If code changed, give one
   fresh reviewer, which changes nothing, the design or task and the whole diff.
   Fix the valid findings as a stage named `review-fix`, and run again only the
   checks that the fix can change.

### Decide and keep going

Work until `review` is done. Do not end your turn between stages, and do not ask
the user to confirm a stage, a choice, or a fix.

- **The design or task leaves a choice, or is wrong about a detail:** take the
  smallest option that meets its goals and follows the repository. Add
  `Design-Decision: <choice and reason>` to the commit message.
- **A stage fails:** find the cause before the next attempt. Give the third
  attempt to `hard implementation`. After three failures the stage is blocked.
- **A check cannot run:** run the closest check that can. Commit with
  `Unverified: <check and reason>`.
- **A stage is blocked:** save its diff beside the workflow file, undo only that
  diff, and run every stage that does not need it.

Never weaken or skip a check, or change a test to match wrong code, to continue.
Put each `Design-Decision:` and `Unverified:` line in the stage's issue comment.

## Phase D: Report

Return one consolidated report in the chat: a result table, the commits by
stage, issue one-liners, every decision you made, gaps or dropouts, the race rule when
used, and what is blocked or unverified.

To resume in any session, run this skill on the same input again. The workflow
file and the commits say which stages are left.
