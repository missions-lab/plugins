---
name: coordinate-pr-follow-up
description:
  Routes requested corrections on an existing implementation PR, review
  feedback, check repairs and merges. A request to review a PR goes directly to
  the reviewer.
---

# Follow a pull request

For a pending spec correction, approval to build or unfinished first handoff,
use `coordinate-change-delivery`.

## Merge

Compare the handoff and later decisions with fresh GitHub facts for every
required PR. A closed unmerged PR remains outstanding unless replaced or dropped
from scope. If all required changes landed, request completion before ending the
turn with `no_reply`. Otherwise keep the item open and end quietly.

## Automatic repairs

Verify the exact PR, current head, failing check and developer who implemented
the change in this chat. If there is no such developer, the event is stale or
already handled, or the spec is pending, start no agent and end without a reply.

Limit automatic repairs to three attempts per pull request. Count only earlier
developer assignments started by failed checks on this exact
`owner/repo#number`. Exclude the initial implementation, test retries,
redeliveries, a person's requests and work on other pull requests.

- With zero, one or two prior assignments, give the developer the first, second
  or third attempt respectively. Number the brief accordingly, e.g.
  `Automatic repair 3 of 3 for owner/repo#number`.
- If the third has already run, report the remaining failure once and wait for a
  person. A person can ask for more work at any time.

## Feedback and repairs

Return to the developer who worked on this PR in this chat, even after someone
else pushed. Only for a person's request with no such task, assign a developer
to the existing PR and branch. Skip independent review for feedback and repairs.

- For review findings or requested corrections, open the brief with “Use your
  `address-pr-feedback` skill.” Include the person's words and any review link.
  Distinguish a direct mention from findings in a submitted review. If the
  person also asks to fix CI, include the failing checks in this assignment.
- For a check repair alone, open the brief with “Use your `fix-pr-checks`
  skill.” Include the failing check and the person's request or the automatic
  attempt number.

Wait for the developer's report and verify the current checks before deciding
whether to reply. The head can move beyond the last reviewed commit.

- Report blockers, unavailable review requests and decisions for a person.
- Reply once to a direct mention, even inline, or to feedback that needs an
  answer outside a review thread. The developer replies to findings in a
  submitted review.
- Otherwise end without a reply, including after a successful automatic repair.

People decide disputes, resolve threads, approve and merge.
