---
name: verify-draft-change
description:
  Verifies a draft we built before handoff, including a build on an approved
  spec branch. Excludes proposals and standalone review requests. A clean final
  check needs only a review invitation.
---

# Verify a build

Check each draft at the supplied commit against the original request, decisions,
intake findings and applicable spec. Verify the evidence for the full change.

On the first pass, if the author can fix anything, return all findings privately
to the coordinator and stop. Check the revision once more.

For each completed review, leave the PR in draft.

- Clean, including a docs-only change. Keep the verdict in your report. Your
  only GitHub action is to request the person's review.
- Unresolved findings. Post just the findings that still need a fix or decision
  on the affected PR, then request the person's review.

Report the verdict, commit and invitation result for each draft.
