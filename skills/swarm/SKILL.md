---
name: swarm
license: Apache-2.0
disable-model-invocation: true
description: >-
  Implements a reviewed design. Writes a workflow file that splits the design's
  plan into stages, then runs independent stages in parallel, each with a fresh
  implementer, one narrow check, one commit and one comment on the design issue,
  and runs the full checks and a fresh review of the whole diff once at the end. Use when a design document or design issue is ready
  to build, or to resume one that is partly built. Don't use for a small change
  without a design (use egm-lite).
metadata:
  logo: assets/icon.svg
---

# Swarm

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. Stop and report if unreadable.
In Claude Code or Cowork, read `${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

You coordinate. The design says what to build, `workflow.md` says in which
stages, and the commits say which stages are done. Trust those three over your
memory. The design issue shows the user the design and the progress.

**Input:** the path of a design document, or the issue that holds the design.
If you have neither, ask for it.

Running this skill on a design approves its code changes, its local commits, and
comments on its design issue. It does not approve a push, a pull request, a
merge, a new issue, or any other change to an issue.

## Start

1. Read the whole design and the files its implementation plan names.
2. This is the only planned stop. If the design has no implementation plan, or
   an open question that changes its goals or a public interface, ask everything
   in one message. If the design has no issue, also ask there whether to create
   one. Decide any other gap yourself, as below.
3. On the default branch, create a branch. If a file in the plan has
   uncommitted changes, work in a new worktree and leave those changes alone.
4. Find the design's folder, `designs/<design>/` in the main checkout's
   [artifact directory](../../docs/harnesses.md#artifact-directory), so that
   every worktree shares it. The main checkout is the parent of
   `git rev-parse --path-format=absolute --git-common-dir`. If the input is an
   issue and the folder has no `design.md`, save the issue's text there, with
   `Design issue: <link>` below its title. Never commit a file from this folder.
5. Use `workflow.md` in the folder if it exists. Otherwise write it, as below.
   If commits already name stages, keep those stages and split only the
   remaining entries.
6. Tell the user the issue, the workflow file, the branch, and the stages left,
   then begin. Do not wait.

## The design issue

`egm-review` creates it when the user approves the design.

- The issue is the input, or the `Design issue:` line in the design. If there is
  none and the user agrees to create one, follow step 2 of *Design Approval* in
  [classic](../../resources/formats/classic.md#design-approval). Do not ask again on a resume.
- Do not edit the issue's text or close it. A later decision goes in a comment.
- After each stage's commit, add one comment: the stage and its entries, the
  commit, the check and its result, and each `Design-Decision:` and
  `Unverified:` line. Also comment when a stage is blocked, and with the report
  of the review stage.
- Before each new stage, add any comment that a finished stage lacks.
- Never post a secret, a local path, or a raw log.
- If there is no issue, or a post fails, continue without it and say so in the
  report.

## Write the workflow

Follow the [example](references/workflow.md).

- A stage is a group of numbered plan entries that one implementer builds in
  one pass, and that leaves the repository building. Put entries that change the
  same files, or that need each other, in one stage. Every entry is in exactly
  one stage.
- Plan for width. Stages with no arrow between them run at the same time, so
  split work that touches different files into separate stages, and do not
  order stages that do not need each other.
- Point to entries by number. Do not restate the design, or the two can differ.
- `role` is a role in *Model Roles*. Use `hard implementation` for concurrency,
  GPU kernels, numerics, or an interface that several modules use.
- `check` is the narrowest command that runs the code the stage changes, such as
  one test file or one build target. Take it from the design's verification plan
  or the repository's own commands. The full test suite, a slow end-to-end run
  and a benchmark belong to `review`, not to a stage.
- An arrow means the second stage needs code that the first one adds. Draw no
  other arrow. Two stages with no path between them must not change the same
  file. The last stage is `review`.
- Do not record progress in the file. The commits hold it.

## Each stage

1. Reread the workflow file, the design's plan, and `git log`. A stage is done
   when a commit names it. Take every stage whose earlier stages are done, and
   run them at the same time.
2. Spawn one fresh implementer for each of them, all in one message, with the
   stage's role. When more than one stage runs, give each implementer its own
   git worktree of the branch (`isolation: worktree` in Claude Code, otherwise
   `git worktree add --detach`), so that no stage sees another's half-finished
   files. Use your harness's
   general agent type (`general-purpose` in Claude Code), not one from another
   plugin. Give it the design, the stage, and these rules: follow the
   repository's own instructions, change only the files its entries name, write
   each new test first and report how it failed, run only the stage's `check`,
   do not commit, and if the design is wrong or leaves a choice open, report it to you
   instead of deciding.
3. As each one returns, compare its diff with its entries. Apply the diff to
   the branch's checkout, remove the worktree, and run the stage's `check`
   yourself there. The implementer cannot pass its own stage. Run
   nothing wider here: the review stage runs the full checks once. If a stage
   fails, give a new implementer the diff and the failure, and go on with the
   other stages.
4. Commit only this stage's files. The message says what changed and the check's
   result, and ends with:

   ```text
   Design: <issue, or the design's path if it has none>
   Design-Stage: <stage> (entries <numbers>)
   ```

5. Comment on the design issue, then take the next stages without asking.

## Decide and keep going

Work until the review stage is done. Do not end your turn between stages, and do
not ask the user to confirm a stage, a choice, or a fix.

- **The design leaves a choice, is wrong about a detail, or needs a file outside
  the plan:** take the smallest option that meets the design's goals and follows
  the repository. Add `Design-Decision: <choice and reason>` to the commit
  message. If the design is a committed file, correct it in that commit.
- **A stage fails:** find the cause before the next attempt. Give the third
  attempt to `hard implementation`. After three failures the stage is blocked.
- **A check cannot run:** run the closest check that can. Commit with
  `Unverified: <check and reason>`.
- **A stage is blocked:** save its diff beside the workflow file, undo only that
  diff, and run every stage that does not need it. Then review what is done.

Never weaken or skip a check, or change a test to match wrong code, to continue.

Ask the user only when going on would change the design's goals or a public
interface it defines, destroy data, or need an action this run does not approve.
Treat that stage as blocked, finish the others first, then ask everything in one
message.

## The review stage

1. Run every check in the design's verification plan once, and follow
   [prove](../prove/SKILL.md) for the whole change. If a check fails, the
   stage that owns the failing code is not done: fix it the same way as a stage.
2. Spawn one fresh reviewer of the same agent type, and tell it to change
   nothing. Give it the design and the diff from the parent of the first stage's
   commit to now. Ask where the diff misses the design, goes past it, or breaks
   something, also in code outside the diff that depends on it, with a
   `file:line` for each finding.
3. Check each finding at its citation. Fix the valid ones the same way as a
   stage, with `Design-Stage: review-fix`, and run again only the checks that the fix
   can change. Drop the rest with a reason. Run one round.
4. Report the issue, the commits by stage, every decision you made, the check
   results, each finding and what you did with it, and what is blocked or
   unverified. Then stop.

To resume in any session, run this skill on the same design again.
