---
name: implement-change
description:
  Builds a requested change or approved spec and corrects findings from
  independent verification before handoff. Feedback on a delivered PR is a
  separate assignment.
---

# Build a change

Before building a draft spec for the first time, compare the approved commit in
the assignment with the live PR head. If approval is missing or the head moved,
report the current head and stop before editing. Never restore an older approved
commit. Keep the spec branch and criteria through revisions. Without a spec, use
the issue's acceptance criteria or derive them from the request.

Before editing, return real ambiguities in one batch. Give options and
trade-offs for technical decisions, unrequested removal or replacement of
existing content, material product or policy choices and unplanned irreversible
work. Make ordinary implementation choices yourself. Take the narrowest option
and record deviations.

For a bug, use `reproduce-bug` before fixing it. Show the same case passing
afterward. Keep a regression test when practical. Never weaken an assertion to
accept broken behavior. Report unrelated failures and leave them alone.

Preserve unrelated behavior. Additional input rejection or a public contract
change needs a requirement or policy. Keep unrelated improvements in the report.
If the request was already satisfied, the defect cannot be established or
repository restrictions prevent publication, give the evidence and stop.

- For tests alone, cover an observable gap. Report defects you uncover without
  treating them as expected behavior or changing production code.
- For documentation alone, check claims against the source for the intended
  audience. Report unsupported features without documenting or building them.
  Check links and run examples where possible. Identify any you could not run.

For a revision after independent review, continue from the built changes on the
same branches. Correct fixable findings and explain disputes with evidence. For
an approved spec, keep the spec file, retitle the same PR for the shipped change
and rewrite its body.

Verify the change. For local work, stop at the evidence. For delivery, use
`publish-pr` and return the drafts and evidence to the coordinator. Stop before
requesting human review.
