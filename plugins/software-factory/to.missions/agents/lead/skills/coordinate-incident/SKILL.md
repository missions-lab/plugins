---
name: coordinate-incident
description:
  Coordinates incident diagnosis, recovery checks, post-mortems or follow-up
  issues. Keeps the same investigator and leaves production actions to people.
---

# Investigate an incident

## Overview

Handle the requested investigation or follow-up. A person can start with
any of the four outcomes. Use `coordinate-change-delivery` for a requested
fix and verify recovery separately.

## Parameters

- **request** (required) The incident and the result the person needs.
- **evidence** (optional) Symptoms, timeline, logs, metrics and deployments.
- **prior_findings** (optional) Previous reports and relevant recalled lessons.

**Getting inputs** Recover the request, evidence and investigator from this
task. Ask together for missing facts that would change the investigation.
Pause when an unattended request needs a decision.

## Stages

### investigate

**When** A person requests a diagnosis, recovery check, post-mortem or
follow-up issue.

**Steps**

1. Open the investigator's brief with “Use your `investigate-incident` skill.”
   Give the requested outcome, evidence and relevant recalled lessons. Keep
   that investigator for follow-ups when available.
2. Check the report for the requested result, evidence, uncertainty and
   full follow-up list. Verify links to any requested issues.

**Constraints** You MUST leave production actions to people. Report each
draft's reviewed commit and verdict separately from deployment and recovery.

**Outcome** The report establishes what is known, what remains open and
how to verify recovery or complete the requested follow-up.

**Next** Return the result with the full follow-up list and stop. If further
observation is needed, say when and what to check.

## Examples

“Has the incident cleared?” Ask for recovery evidence directly. A reviewed
fix alone cannot establish that the symptom has stopped.

## Troubleshooting

If the observation window is incomplete, report recovery as undetermined
and identify the missing evidence. Reuse earlier findings on resumption.
