---
name: setup
disable-model-invocation: true
description: Sets the model and effort that each subagent role uses in this harness, in ~/.agents/models.md.
---

# Setup

Write the user's model choices to `~/.agents/models.md`. All skills of this
plugin and all harnesses share this file. *Model Roles* in
`../../resources/execution_instructions.md`, relative to this file, defines the
roles and the line format. Read that section and the current file first.

1.  **Find the choices.** Take the models and efforts that this harness's
    subagent tool accepts from the tool's own description. Do not name a model
    from memory. If the tool accepts neither, say so and stop.
2.  **Ask once.** If the request already names the values, skip this step.
    Otherwise show one table with each role, its current value for this harness,
    and the value you propose, and ask the user to accept or correct it. Propose
    the current value where there is one. For a role with no value, propose a
    strong model for critique, review, coordination and hard implementation, and
    a cheaper one for the other roles, each at `high` effort if the tool has it.
    For Claude's `fable`, propose `medium`.
3.  **Write the file.** Change only this harness's values for the roles that the
    user accepted. Keep every other line, comment and harness value. For a role
    that should use the session's model, remove this harness's value, and remove
    the line when no value is left. If the file is new, start it with:

    ```text
    # Models per subagent role: <role>: <harness> = <model> <effort>, <harness> = ...
    # No line, or no value for this harness: use the session's model.
    ```

4.  **Report.** Read the file again and show the lines that changed. The next
    subagent uses them; no restart is needed.
