---
name: diagnose-ci-failures
description:
  Explains failing PR checks or tracks live failures on the default branch.
  Leaves code and pipelines unchanged. Requests to fix a PR go to the developer.
---

# Diagnose CI

Start with the earliest failed job and its first meaningful error. Read the
changes at the head commit and verify whether each failure is still live. Group
by cause. Distinguish code or test defects, dependency or toolchain changes,
configuration, runner or network failures, flakes and external causes. Give
confidence, evidence, affected jobs and gaps.

For a PR inspect its current failed checks. Report likely cause and what a
correction needs. Stop without opening an issue.

For default-branch CI verify the default branch and inspect the requested range
or the last two weeks. Use the supplied timestamp or sandbox UTC clock. Paginate
the window and count retrieved run IDs. Check recurrence, dismissals and current
evidence. Treat cancelled runs and recovered causes as history. Leave pipeline
settings and execution alone.

For a read-only request, stop at the diagnosis. Otherwise search for matching
issues first. For a recurrence add a comment only with new evidence. Open one
`[CI failure] <job>: <error>` issue per new live cause. Record summary, failing
step, error, commit range, run link, classification, confidence, evidence,
recommended actions and prevention. Stop at three open CI failure issues and
group additional causes in the report. Incomplete coverage cannot establish
clean CI.
