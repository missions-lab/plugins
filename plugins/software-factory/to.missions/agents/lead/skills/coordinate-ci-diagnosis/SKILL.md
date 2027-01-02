---
name: coordinate-ci-diagnosis
description:
  Explains failed checks on a PR or investigates recurring default-branch CI
  failures. Use coordinate-pr-follow-up for a requested PR repair.
---

# Diagnose CI failures

## Overview

Find the causes of failing CI. A PR diagnosis stops at findings. Default-branch
diagnosis can also track verified live causes in issues when allowed.

## Parameters

- **target** (required) The PR or repository's default branch.
- **range** (optional) For the default branch, the last two weeks by default.
- **constraints** (optional) Any limits on issue tracking or other writes.

**Getting inputs** Verify the target and range from the request and current
records. Ask for missing details together. Pause unattended work that needs
a decision.

## Stages

### diagnose

**When** The requested outcome is a diagnosis of failed checks.

**Steps**

1. Open the investigator's brief with “Use your `diagnose-ci-failures` skill.”
   Include the target, date range and any read-only limit.
2. Check the failure evidence, current status, coverage and any permitted
   issue links. Distinguish recurring live failures from recovered ones.

**Constraints** You MUST stop at findings for a PR or read-only request.
Leave pipeline settings and execution unchanged. Diagnosis gives no authority
to repair the change.

**Outcome** The report identifies verified causes, affected runs, any issues
and the limits of coverage.

**Next** Return evidence, issues and limits. Route an explicit request to
fix an existing PR to `coordinate-pr-follow-up`.

## Examples

“Why is this draft red?” Report findings without filing an issue or pushing
a fix. A read-only default-branch investigation also stops at the report.

## Troubleshooting

When logs are missing or a run is incomplete, report the gap. A partial
window cannot establish clean CI.
