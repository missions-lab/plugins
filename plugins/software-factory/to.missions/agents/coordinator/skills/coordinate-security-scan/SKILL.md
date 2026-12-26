---
name: coordinate-security-scan
description:
  Coordinates a requested or scheduled security scan of code and dependencies,
  including a check for safe upgrades. A question about one finding needs only
  an answer.
---

# Coordinate a scan

Start both assignments before waiting, including for a read-only scan. Keep both
briefs within the requested scope and carry over any read-only limit.

- Open the auditor's brief with “Use your `security-and-hardening` skill.” Ask
  for findings on the requested changes (by default, the last two weeks) and
  vulnerable dependencies without a safe minor or patch upgrade.
- Open the developer's brief with “Use your `update-dependencies` skill.” Ask
  them to check the manifests for safe minor and patch upgrades.

After both reports arrive, if there are new upgrade drafts, return to the same
developer with “Use your `update-dependencies` skill. Invite the requester to
review the upgrade drafts.” Report unavailable invitations. Leave approval and
merging to people.

Report findings and limits. Only report a clean result when both checks finished
and found nothing new. Missing access or an incomplete check leaves the scan
open. Open no issues for scan findings. A person can ask for a separate fix or
spec, or dismiss a finding with a reason. Save each dismissal to permitted
repository memory with its reason.
