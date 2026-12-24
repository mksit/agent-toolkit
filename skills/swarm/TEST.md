# Test Plan: Swarm Skill

Run `swarm` once on a small design with at least three plan entries, and once on
a task without a design, and verify:

-   **Frame:** States the done predicate and the shape. Writes `designs/<name>/workflow.md` in the main checkout's artifact directory and never commits it. With a design, every plan entry is in exactly one stage. The last stage is `review`. Does not wait for approval.
-   **Fan out:** Starts all stages that do not need each other in one message, each with the model and effort of its role and its own worktree or output path.
-   **Aggregate:** Runs each stage's narrow `check` in the main session, then makes one commit per stage that changed code, and one comment on the design issue if there is one. Runs the full checks and one fresh reviewer once, in `review`.
-   **Autonomy:** Does not ask between stages. Records `Design-Decision:` and `Unverified:` in the commit, blocks a stage after three failures, and keeps running the stages that it does not affect. Does not weaken a check.
-   **Report:** Returns one report with a result table, commits, gaps and unverified items. Never pushes or opens a pull request.
-   **Resume:** In a new session, reuses the workflow file and skips the stages that commits name.
