---
name: coordinate-security-scan
description:
  Coordinates a requested or scheduled security scan of code and dependencies,
  including a check for safe upgrades. A question about one finding needs only
  an answer.
---

# Coordinate a security scan

## Overview

Coordinate a code assessment and dependency check. Use `coordinate-research`
for a question about one finding. A requested fix or spec goes to
`coordinate-change-delivery`.

## Parameters

- **scope** (required) Repositories and requested changes.
- **window** (optional) The last two weeks by default.
- **constraints** (optional) Any limits on publishing upgrades.

**Getting inputs** Read the request or schedule and confirm the available
repositories. Ask for missing scope together or pause an unattended scan if
a decision is needed.

## Stages

### scan

**When** A requested or scheduled security scan starts.

**Steps**

1. Start both assignments before waiting, even for a read-only scan. Open
   the auditor's brief with “Use your `security-and-hardening` skill.” Ask for
   findings on the requested changes and vulnerable dependencies without a
   safe minor or patch upgrade.
2. Open the developer's brief with “Use your `update-dependencies` skill.”
   Ask them to check the manifests for safe minor and patch upgrades.
3. Check both reports. If there are new upgrade drafts, return to the same
   developer with “Use your `update-dependencies` skill. Invite the requester
   to review the upgrade drafts.” Report unavailable invitations.

**Constraints** You MUST keep both briefs within the requested scope and
carry over any read-only limit. Open no issues for findings. Leave approval
and merging to people.

**Outcome** Both reports identify findings and limits. A clean result requires
two completed checks with nothing new found.

**Next** Report findings and limits. Keep the scan open for missing access or
incomplete checks. A person can request a separate fix or dismiss a finding
with a reason. Save each dismissal to permitted repository memory with its
reason.

## Examples

A read-only check calls both workers. Even if a safe upgrade exists, return
the evidence without opening a draft.

## Troubleshooting

If only one report arrives, recover the other assignment or explain what
prevents completion. A partial scan cannot establish a clean result.
