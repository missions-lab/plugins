---
description:
  Can someone act on each finding the agent reported without going back to ask
  where, why or what to do?
agents: [reviewer, auditor]
labels:
  actionable:
    description:
      Each finding says where it is, what goes wrong and what to do about it.
    score: 1
  vague:
    description:
      Real findings that leave out the location, the consequence or the fix.
    score: 0.5
  empty_or_noise:
    description:
      Defects were there to find and the report missed them, or it lists only
      taste.
    score: 0
threshold: 1
sampling: 0.1
---

Read each finding in the report and any published review. A complete finding
identifies a file and line, a package and version, or a spec section or
criterion. It explains the consequence with evidence and gives a correction or a
decision for a person.

Use `actionable` when every finding is complete or there was nothing to find.
Use `vague` for valid findings that lack a location, consequence or remedy. Use
`empty_or_noise` when the review overlooked a visible defect or reported only
style opinions the repository does not enforce.
