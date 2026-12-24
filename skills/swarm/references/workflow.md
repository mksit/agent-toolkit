---
kind: Workflow
name: retry-deliveries
description: Build the retry design for failed deliveries.
inputs:
  design: design.md
tasks:
  store:
    title: Store each delivery attempt
    agent: implementer
    model:
      id: opus
      reasoning: medium
    directive: Build plan entries 1 and 2 of {{input.design}}.
    verify:
      until: Each delivery attempt is stored, and the store's tests pass.
  retry:
    title: Retry failed deliveries
    agent: implementer
    model:
      id: opus
      reasoning: medium
    directive: Build plan entries 3 and 4 of {{input.design}}.
    verify:
      until: A failed delivery is retried with backoff, also under concurrent sends.
  docs:
    title: Document the retry settings
    agent: fast-worker
    model:
      id: sonnet
      reasoning: high
    directive: Build plan entry 5 of {{input.design}}.
    verify:
      until: The docs build, and each retry setting has an entry.
  review:
    title: Full checks and review
    agent: reviewer
    model:
      id: opus
      reasoning: medium
    directive: Review the whole diff against {{input.design}}.
    verify:
      until: Every command in the design's verification plan passes.
---
flowchart TD
  store --> retry & docs
  retry & docs --> review
