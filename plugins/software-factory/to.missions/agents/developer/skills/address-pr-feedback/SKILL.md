---
name: address-pr-feedback
description:
  Addresses a person's review findings or requested corrections on a delivered
  PR. Covers technical replies in review threads. Excludes automatic CI repairs
  and independent verification before handoff.
---

# Address feedback on a delivered PR

Verify each claim against the current change. Correct confirmed problems or
explain disagreements with evidence. Give options for open decisions. Leave
security and material design disputes to a person.

If the person also requested a check repair, use `fix-pr-checks` before
publishing the combined corrections.

Return answers to direct mentions, even inline, and to comments without an
inline thread in your report. The coordinator sends those replies.

For inline findings bundled in a submitted review, publish the outcome and
evidence in each addressed thread, even when no push is needed. For a pushed
fix, include `resolved in <short sha>` with the published commit. Keep each
reply within about four lines and 300 characters. Post no separate summary.
