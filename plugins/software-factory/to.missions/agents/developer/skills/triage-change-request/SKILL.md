---
name: triage-change-request
description:
  Investigates a tracked or unclear change request. Returns findings, missing
  facts and a recommended next step before any spec or implementation.
---

# Triage a change request

Keep scratch work in the sandbox. Stop at findings, before drafting a spec,
committing or implementing a fix.

## Investigation

Read the request, supplied evidence, issue and all its comments, including
earlier triage. Check the relevant code. Identify the requirements for a
feature. For a bug, record the evidence for the cause. If the cause is unclear,
use `reproduce-bug` and include the proof and any test.

Search by symptom, error text and feature name across open issues, issues closed
in the last seven days and open factory PRs. Inspect likely matches. A duplicate
must share the cause. Stop searching at the first confirmed match. Cite similar
reports in References and link any existing implementation.

## Questions

- Answer every candidate question yourself first from the code, the
  documentation and the web.
- Ask only what the reporter alone knows: intent, their environment, their
  reproduction context, a decision only a person can make. Never a fact you can
  verify.
- At most five, in one round, each specific to the issue.
- A duplicate finding replaces questions.
- On a later run, drop answered questions, keep the rest, and never ask again
  what was answered.

## Delivery

For Linear intake, private, local-only or read-only requests, return the
findings in your report only. Otherwise use the assigned GitHub issue. Without
one, adopt a match or open an issue only for work worth tracking. Small work can
stay in the conversation.

For tracked GitHub work, write one findings comment per issue. Update your
earlier comment on subsequent runs. Leave the description alone. Apply
`missions` and use existing labels for type, area, size, priority and status.
Use `duplicate` for a confirmed match and `needs-info` for open questions.
Remove `needs-info` once answered. Apply `triaged` only with no open questions.

Report the request, findings, size, decisions, label changes and recommended
next step with its reason. Return questions to the coordinator.

## Findings comment

```markdown
## Description

What is wrong or what is asked, and where. Five brief sentences or fewer.

## Reproduction / evidence

Steps and proof, or the cause with its evidence.

## Acceptance criteria

The checks that show the work is complete. At most five, each one a check
someone can run.

## Proposed direction

The probable cause and a possible approach. A suggestion, not a decision.

## References

Code locations, test output, error output and links.

## Next step

One line: the recommended action with the reason and the size, or needs info, or
duplicate of #N, or recommend close with the reason. A person acts on it.
```

Omit a section that does not apply. Keep References complete: without it the
next agent collects the context again.

## Size and ambiguity

- XS or S: local and obvious, low risk. M: several files, bounded uncertainty. L
  or XL: cross-cutting, risky or a full feature.
- Priority high for a regression, a crash, data loss or a security problem.
- Ambiguity exists only when a person must decide: more than one behavior is
  reasonable, or an important requirement is missing. Technical uncertainty that
  research can resolve is not ambiguity. The default is none.
