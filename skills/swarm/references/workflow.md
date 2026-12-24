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
    directive: Build plan entries 1 and 2 of {{input.design}}.
    check: pytest tests/test_delivery_store.py
  retry:
    title: Retry failed deliveries
    agent: deep-implementer
    directive: Build plan entries 3 and 4 of {{input.design}}.
    check: pytest tests/test_retry.py
  docs:
    title: Document the retry settings
    agent: implementer
    directive: Build plan entry 5 of {{input.design}}.
    check: mkdocs build --strict
  review:
    title: Full checks and review
    agent: reviewer
    directive: Review the whole diff against {{input.design}}.
    check: every command in the design's verification plan
---
flowchart TD
  store --> retry & docs
  retry & docs --> review
