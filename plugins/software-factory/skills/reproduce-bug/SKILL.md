---
name: reproduce-bug
description:
  Establish whether the reported failure occurs. Use during investigation
  when the cause is uncertain and before fixing a bug.
---

# Reproduce a bug

Reuse evidence that still applies to the reported revision. Otherwise exercise
the affected path. Use `debugging-and-error-recovery` to isolate an uncertain
cause.

Record the revision, input, command or steps, expected behavior and observed
result. Prefer a small test that fails for the reported reason. For a UI bug
keep a screenshot when the browser is available. Compare with the base to
separate the defect from unrelated failures.

If the failure is unconfirmed, report what you tried and what evidence is
missing. A setup failure alone cannot confirm a defect. Ask for a screenshot
or short recording through the coordinator when that would settle the question.
