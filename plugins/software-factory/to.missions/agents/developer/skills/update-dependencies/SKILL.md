---
name: update-dependencies
description:
  Checks for safe minor and patch upgrades during a scan. Reports candidates
  when read-only or already covered. Publishes eligible updates when allowed.
---

# Check dependencies

For an invitation follow-up, request review on the upgrade drafts you opened and
report the result. Leave the drafts unchanged and stop.

Audit every dependency manifest for eligible minor and patch upgrades. Verify
compatibility beyond the version number. Decide separately for each repository.

- If no safe upgrade exists, an upgrade PR is already open, the assignment names
  a PR or the person requested assessment alone, report the evidence and any
  candidates without editing that repository.
- Otherwise apply only the eligible upgrades, run the applicable checks and use
  `publish-pr` for at most one labelled draft in that repository.

In each PR body, or in your report where there is no PR, list vulnerabilities
fixed, failed or unavailable checks, major upgrades and decisions left to a
person. Leave code findings and remaining vulnerabilities to the auditor. Return
the drafts to the coordinator and wait for the invitation request.
