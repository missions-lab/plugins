---
name: fix-pr-checks
description:
  Repairs failing checks on an existing PR when a person asks for a fix or an
  automatic repair is assigned. Excludes requests for diagnosis alone.
---

# Repair failing PR checks

Read the failing job's logs at the current PR head. Compare the same check on
the base. Leave base failures alone. An untouched file alone cannot prove the
base is stale. A flaky check needs evidence of intermittent failure.

Fix only failures attributable to this change. For flakes or unknown causes,
report the evidence and what would settle the cause. Avoid speculative edits.
Recheck the affected behavior and report any check you could not run.
