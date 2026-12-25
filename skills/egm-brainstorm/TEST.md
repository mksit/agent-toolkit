# Test Plan: EGM Brainstorm Skill

## Protocol Verification Checklist

When evaluating or exploring `egm-brainstorm` interactively in chat, verify:

-   **Step 1 (Open-Ended Clarification & Gate):** Drills down into half-baked concepts
    using open-ended chat questions (without structured question tools), each with a
    recommended answer and its reason,
    and enforces a user readiness checkpoint gate before subagent invocation.
-   **Step 2 (Upstream Multi-Lens Ideation):** Evaluates feature concepts across the
    7 specialized Goldfish perspective lenses (Contrarian/YAGNI, Cost/Quota Economics,
    UX Ergonomics, Migration & Compatibility, Observability & SRE, Tech Debt & Maintenance,
    Inventive Catalyst) and passes the resolved non-`openspec/` scratch directory to
    `egm-synthesizer`.
-   **Step 3 & 4 (Concepts Brief Deliverable & Classic Handoff):** Compiles and saves the
    synthesized `concepts_brief.md` artifact outside `openspec/` for user review, keeps
    Steps 1–3 and Options 2–3 CLI-free, and supports `classic` RFC publication or handoff
    to `egm-draft`.
-   **Step 4 (OpenSpec Change-Mode Handoff):**
    -   Lists the recommended option first at each gate, marked `(Recommended)`.
    -   Runs `openspec templates --schema spec-driven --json` **before** `openspec new change`;
        aborts without creating an orphan folder if a custom or shadowed schema is present.
    -   Writes only `openspec/changes/<slug>/proposal.md` with a temporary
        `## Alternatives & Risks` section, skips `docs/designs/SITEMAP.md`, never edits
        `.openspec.yaml`, and directs handoff to `/mksit:egm-draft openspec/changes/<slug>/`.
    -   Prompts single-select on `openspec new change` slug collision (new slug, resume in
        `egm-draft`, or cancel).
    -   When shell or `openspec >= 1.2.0, < 2.0.0` is missing in an OpenSpec repo, warns and allows
        falling back to `classic` only after explicit user acknowledgment that output will
        not be in OpenSpec format.
