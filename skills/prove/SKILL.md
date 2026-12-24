---
name: prove
disable-model-invocation: true
description: Proves a result by checking the real thing, before you call it done or trust it. Use after a task, for a measured number, and in each swarm stage and egm-lite exec.
---

# Prove It Works

Verify every output by checking the real thing directly: run the feature, read
the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached
output, "it compiles") do not count. When a check fails, suspect the observation
method before the system.

Script the check when you can. A deterministic script that reruns the comparison
beats a one-time look. Keep its output where the human can see it, and commit it
only when the trail must be auditable later.

- **Run the feature.** Use the entry a user would use, and compare the output
  with what the goal says. Passing tests are not enough. When one run is slow or
  costly, run it once at the end instead of after each step.
- **See a new test fail.** Run it on the code from before the change, and confirm
  that it fails for the reason you expect. For a bug, reproduce the bug first. Do
  not disturb the user's uncommitted changes to do this. If a test would need
  heavy setup or would mostly test mocks, use the closest check that runs the
  real code instead, and say so.
- **Report the evidence.** Give each command and the result you saw. Name each
  check that did not run, and why. It is unverified, not passed.

## When the evidence is a number

This applies to a speedup, a regression, a throughput, a latency or an eval
result, also when no code changed.

- **Write the decision before you run.** Name the result that would change it,
  and the noise floor. Stop when the run-to-run spread is larger than the effect.
- **Ask "why not double?"** Name the resource or code path that bounds the
  result, from a profile or counters taken during a run. A guess from reading the
  code is not a limiter.
- **List what else the number could be measuring** (errors, skipped or cached
  work, code that never ran, an untuned side, noise, a piece too small to matter)
  and rule out each one with evidence.
- **Keep the run count, the spread, and the limiter with the number.**

The repository's own testing and measurement rules come first.
