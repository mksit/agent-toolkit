# Test Plan: Swarm Skill

Run `swarm` once on a small design with at least three plan entries, and once on
a task without a design, and verify:

-   **Frame:** States the done predicate and the shape. Writes `designs/<name>/workflow.md` in the main checkout's artifact directory and never commits it. With a design, every plan entry is in exactly one task. The last task is `review`. Does not wait for approval.
-   **Fan out:** Starts all tasks that do not need each other in one message, each as the agent its task names, with the model and effort that the workflow file holds for the task, and its own worktree or output path.
-   **Aggregate:** Verifies each task's `verify.until` condition in the main session with a narrow command, then makes one commit per task that changed code, and one comment on the design issue if there is one. Runs the full checks and one fresh reviewer once, in `review`.
-   **Autonomy:** Does not ask between tasks. Records `Design-Decision:` and `Unverified:` in the commit, blocks a task after three failures, and keeps running the tasks that it does not affect. Does not weaken a check.
-   **Report:** Returns one report with a result table, commits, gaps and unverified items. Never pushes or opens a pull request.
-   **Resume:** In a new session, reuses the workflow file and skips the tasks that commits name.
