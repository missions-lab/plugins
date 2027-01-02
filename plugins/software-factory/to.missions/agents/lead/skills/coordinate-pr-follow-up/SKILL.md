---
name: coordinate-pr-follow-up
description:
  Routes corrections on a delivered implementation PR, review feedback, failing
  checks and merges. A standalone review uses coordinate-pr-review.
---

# Follow a pull request

## Overview

Use this for an existing implementation PR, even a draft in a new chat.
For a pending proposal, approval to build or an interrupted first handoff,
use `coordinate-change-delivery`. For diagnosis alone, use
`coordinate-ci-diagnosis`.

## Parameters

- **pull_request** (required) The repository and PR number.
- **request** (required) The person's words or verified event.
- **handoff** (optional) The outstanding changes and any later decisions.

**Getting inputs** Check the current head, checks, prior assignments and
handoff. Ask for missing facts together. If unattended, wait for a person
when a decision is needed. A stale event, duplicate or ordinary approval
alone requires no repair or reply.

For a merge, stay in the current stage. Compare the handoff and later
decisions with fresh GitHub facts for every required PR. A closed unmerged
PR remains outstanding unless replaced or dropped from scope. If all
required changes landed, request completion before ending the turn with
`no_reply`. Otherwise keep the task open and end quietly.

## Stages

### repair

**When** Actionable feedback or a requested fix applies to a delivered
implementation, or an automatic failure passes the checks below. Check
eligibility before entering repair.

**Steps**

1. Return to the developer who worked on this PR in this chat, even after
   someone else pushed. Only for a person's request with no such assignment,
   assign a developer to the existing PR and branch.
2. For review findings or requested corrections, open the brief with “Use your
   `address-pr-feedback` skill.” Include the person's words and any review
   link. Distinguish a direct mention from findings in a submitted review.
   If the person also asks to fix CI, include the failing checks in this
   assignment.
3. For a check repair alone, open the brief with “Use your `fix-pr-checks`
   skill.” Include the failing check and the person's request or the automatic
   attempt number.
4. Wait for the developer's report and verify the current checks. The head
   can move beyond the last reviewed commit.

**Constraints** You MUST skip independent review for feedback and repairs.
People decide disputes, resolve threads, approve and merge.

**Outcome** The developer's report and live PR show the corrections, check
results and remaining blockers.

**Next** Report blockers, unavailable review requests and decisions for a
person. Reply once to a direct mention, even inline, or to feedback that
needs an answer outside a review thread. The developer replies to findings
in a submitted review. Otherwise end without a reply, including after a
successful automatic repair. If required merges remain, return to the
`handoff` stage in `coordinate-change-delivery`. A standalone repair can
finish at its own agreed outcome. Routed feedback alone cannot close an
existing task.

#### Automatic repair eligibility

Verify the exact PR, current failing check, verified push to the current
head and the available developer who implemented the change in this chat.
For a stale or handled event, a missing owner or a pending spec, start no
worker and end without a reply.

Count only previous developer assignments started by failed checks on this
exact `owner/repo#number`. Exclude the initial implementation, test retries,
redeliveries, a person's requests and other PRs. With zero, one or two prior
assignments, number the next brief accordingly, for example “Automatic repair
3 of 3 for owner/repo#number”. If the third has already run, report the
remaining failure once and wait for a person. A person can ask for more work
at any time.

## Examples

- “Fix the review findings and CI.” Give the developer one assignment.
- One of two required PRs merges. Keep waiting in handoff without starting a
  repair.

## Troubleshooting

If a repair may already have pushed, check the assignment, PR head and
publication evidence. Stop and report uncertainty before repeating work.
