<!--
Copyright 2026 Google LLC.
SPDX-License-Identifier: Apache-2.0
-->

# Codex integration

## Choose or resume a workflow

Start with `/mksit` (or select **/mksit** in the skill picker) to choose or resume
the next workflow from the request and current artifacts. The router reads
the selected skill from the same installation and preserves its approval gates.
Check requirements for the active phase; supported intake or checklist work
does not require tools needed only by a later independent review.

Describe the task, or use an action such as `/mksit draft` or `/mksit review`.
Explicitly named specialists take precedence; otherwise active workflow state
owns its phase triggers before action arguments select another workflow.
EGM uses relevant project context and adapts explanations to stated preferences
and familiarity shown in the conversation. New users get a brief explanation;
active work resumes without repeated onboarding. Guidance never changes gates.
Existing specialist commands remain available.

Command spelling and skill discovery depend on the host. Verify the installed
entry point in a fresh session. If a required capability is absent, stop the
affected phase, name what is missing, and preserve any completed artifacts.

## Check capabilities before starting

Check the current chat's tools before intake, artifact creation,
or reviewer dispatch. Web and desktop labels do not establish capabilities.

- Full EGM workflows require readable bundled resources and writable artifacts.
  Before any Goldfish stage, also verify a native subagent tool can start a
  fresh context, following the isolation rules below. Never simulate reviewers
  or silently substitute same-context critique for independent review.
- Repository workflows additionally require access to the requested repository
  and command execution. Do not assume that installing the plugin grants either.

If a required capability is absent, stop before starting the affected phase,
and name what is missing.

## Install and locate the plugin

For Codex CLI, install the whole plugin, including its personas and standards:

```sh
codex plugin marketplace add mksit/agent-toolkit
codex plugin add mksit@agent-toolkit
```

Start a fresh session after installation. Select the installed `mksit` skill
from the available skills. Use its discovered absolute `SKILL.md` path;
do not assume a particular cache directory, version, or checkout location.

From `<plugin>/skills/<skill>/SKILL.md`, the plugin root is three parent
directories above the file. Resolve bundled `agents/`, `resources/`, and
`docs/` paths against that root. Resolve `references/` against the active
skill's directory. Resolve user documents and generated artifacts against
the user's working directory. Never substitute similarly named files in the
user's project for bundled personas or standards.

Write briefs, drafts, and reports to the artifact directory, `.agent_space/` at
the repository root. In a linked git worktree, use the root of the main checkout
(the parent of `git rev-parse --path-format=absolute --git-common-dir`), with no
confirmation. Create the folder if it does not exist. Put the files of one
design in its `designs/<design>/` subfolder, as
[Artifact Directory](harnesses.md#artifact-directory) says, and pass that
subfolder to subagents as `ScratchDir`. Never place scratch briefs, drafts, or
reports inside `openspec/`; if the folder resolves inside `openspec/`, stop and
ask the user for an output directory outside `openspec/`.

In ChatGPT Work, a skill may be exposed through a cloud resource identifier
while supporting files live in the installed local bundle. Use the installed
path supplied by the skill inventory or installation metadata for those files;
do not construct cloud resource identifiers for arbitrary supporting paths.
If no installed path is available, report the missing capability instead of
guessing a cache location. Read reviewer filenames and frontmatter from the
bundle: a role such as `egm-design` maps to `agents/design_critic.md`, not
`agents/design.md`. Confirm each resolved path before dispatch.

## Fresh-context reviewers

Inspect the available native subagent tool schema. Tool names can be
namespaced and vary by Codex version. When `spawn_agent` exposes
`fork_context`, explicitly set `fork_context: false` for every Goldfish.
When the schema instead exposes `fork_turns`, use `fork_turns: "none"`.
This applies to reviewers launched by a synthesizer too. Use a general-purpose agent
and pass absolute paths to the persona, standards, target document, and
explicitly selected reading list. Do not pass the parent transcript, private
reasoning, or answers the document is supposed to explain.

Before you spawn any subagent, follow *Agent Models* in
`resources/execution_instructions.md`, resolved against the plugin root.

Require the reviewer to read its persona, target, and every supplied standard
before returning findings. A missing read or inaccessible file is an incomplete
review, not a clean result. Verify native tool results when the host exposes
them; a parent-written completion summary is not equivalent evidence.

Wait for actual reviewer completion before synthesizing findings. Propagate
failures and timeouts; a launched reviewer is not a completed review. If
nesting is unavailable, dispatch reviewers directly from the parent while
preserving the same isolation. If the available tool cannot establish a fresh
context, stop the Goldfish review and report that limitation.

Fresh conversation context does not isolate the filesystem, configured memory
services, or project instructions. Do not retrieve conversation history or
memory to supply missing design context. An isolation test should use a unique
parent-only marker and check the actual child result, not the parent's claim.

The `fork_context: false` and `fork_turns: "none"` options concern parent
conversation turns. They do not prove that Codex excludes host instruction
files. Issue [#237](https://github.com/google/elephant-goldfish-model/issues/237)
reports that Codex CLI 0.166.0 injected project and user `AGENTS.md` files
despite `fork_turns: "none"`. Treat instruction-file exclusion as unverified
unless a separate child-context probe confirms it for the tested host version.

## Questions and artifacts

The shared skills' question payloads describe the intended interaction, not a
literal Codex API. Use a structured question tool only when it is available
and permitted in the current mode, mapping to its actual schema. Otherwise
ask one plain-text question and wait for the answer. Preserve the skill's
readiness and section approval gates; tool unavailability is not approval.

Link generated artifacts with absolute-path Markdown links such as
`[design draft](/absolute/project/design_draft.md)`. For paths containing
spaces use `[design draft](</absolute/my project/design_draft.md>)`.
Do not use `file://` links in Codex chat.

## Verification

Installing or discovering
the plugin alone does not establish end-to-end workflow support.

## ChatGPT

Enterprise, Business, and Edu workspaces can import the plugin via Admin > Plugins > Add > Import marketplace.
Set the repository URL to `https://github.com/mksit/agent-toolkit` and marketplace path to `.agents/plugins`.
Skills are accessible via `@mksit` for direct interaction.
Check the native tools in the current chat before starting a Goldfish review.
Some ChatGPT Work sessions expose native `spawn_agent` with `fork_turns: "none"`.
Use the fresh-context instructions above when those tools are available. If
they are absent, stop and report that isolation is unavailable; never simulate
reviewers in the parent context. Availability in one Work session does not
establish support across every ChatGPT mode or account.
