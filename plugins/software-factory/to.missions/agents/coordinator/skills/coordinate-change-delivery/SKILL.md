---
name: coordinate-change-delivery
description:
  Coordinates a new change from intake through an optional spec, approval,
  implementation and independent review. Resumes an interrupted first handoff.
---

# Deliver a change

## Overview

Take a request through the steps needed for the agreed outcome. Stop at
intake, a draft proposal or local work when requested. Answer private planning
questions in chat. For an implementation already handed over, use
`coordinate-pr-follow-up` to handle repairs.

## Parameters

- **request** (required) The person's requested result and stopping point.
- **source** (optional) The issue, event or record that prompted the work.
- **draft_pr** (optional) An existing proposal or implementation draft.

**Getting inputs** Check the request, later decisions, worker reports and
current draft heads. Recover the author and prior review rounds before
resuming. Keep the same developer across repositories through the last
correction. Assign one step at a time. Ask for missing facts together and
return the answers to that worker. Pause unattended work for human decisions.

## Stages

### triage

**When** Intake is tracked, the person asks for investigation before a change,
or the scope, reproduction or cause is uncertain.

**Steps**

1. Open the developer's brief with “Use your `triage-change-request` skill.”
   Include the request and known matches. The developer alone searches for
   existing work.
2. Check the findings. When intake pauses or ends, link the findings comment
   or give the findings in chat if there is no comment.

**Constraints** You MUST wait for findings even if a build request arrives
during triage. Leave closing the issue to a person.

**Outcome** The evidence identifies a duplicate, a satisfied request, an
open decision or a change that can proceed.

**Next** Stop for a duplicate or satisfied request. For intake alone, recommend
the next step and stop. For a material trade-off or unresolved product decision,
explain why a spec would help and offer one unless already requested. Enter
`spec` when requested or accepted. A clear, authorized change can go to `build`.

### spec

**When** The person requests or accepts a draft proposal, corrects one or
needs to decide whether to build an existing proposal.

**Steps**

1. Recover the draft, its author and any decision already made. For an
   approval, check the existing draft directly.
2. For drafting work, open the author's brief with “Use your
   `spec-driven-development` skill. Deliver the proposal in a draft PR and
   stop before implementation.” Follow the applicable case below.
3. Link the draft and commit, any assessment and verdict, open decisions and
   any unavailable invitation. Ask for approval or corrections when needed.

**Constraints** You MUST confirm approval of the live head and intent to build
now before starting implementation. Resolve open decisions before building.

**Outcome** The person has the proposal, exact commit and any assessment
required on that commit.

**Next** Finish a draft-only request when delivered. Otherwise stay here for
corrections or approval. If the head changed, leave the branch untouched and
ask for approval of the current draft. Enter `build` only when authorized.

#### New proposal

Wait for answers unless the person asks to proceed with questions open. Check
the risk rating. Ask its author if missing. A routine draft goes straight to
the person. For high risk, even on a spec-only request, open the reviewer's
brief with “Use your `assess-high-risk-spec` skill. First pass.”

For fixable findings, even under a blocked verdict, give the author the original
request, decisions, findings and evidence for one revision using
`spec-driven-development`. Give the same reviewer the new commit, findings and
disputed evidence. Repeat the review opening with “Second pass.” Stop after
that pass. Verify the draft is open at the assessed head. Require a link to
the assessment posted on the final spec commit, even when clean. Stop and
report any missing evidence.

#### Correction requested by the person

Give the author the existing draft and the person's words or review link.
Skip independent review even at high risk. Return the revised draft and
commit directly to the person for approval and stop.

### build

**When** A clear change can proceed, a draft is authorized for implementation
or the first implementation review found something fixable.

**Steps**

1. Check for work already underway or delivered. Before building a draft,
   compare the approval with the live head and give the author the exact
   approval or review link.
2. Open the developer's brief with “Use your `implement-change` skill.”
   Include the original request, decisions and relevant findings and evidence.
3. Check the test evidence, each resulting draft head and any remaining gaps.

**Constraints** You MUST keep the same developer for this change and its
revisions. Avoid duplicate assignments after an interruption.

**Outcome** The developer provides verified drafts, a local result or
evidence explaining why no change was made.

**Next** Report local work and stop. For no change, report the evidence and
any useful proposal or ask what would reproduce the defect. Send draft builds
to `review`, including an implementation on the approved spec branch.

### review

**When** A new or revised draft implementation needs independent verification,
including when the first handoff was interrupted.

**Steps**

1. Verify each draft head. Recover the last confirmed pass on resumption.
   For a first review, open the independent reviewer's brief with “Use your
   `verify-draft-change` skill. First pass.” Include the intake findings and
   test evidence.
2. On return from one revision, give the same reviewer the new commits,
   findings and disputed evidence. Open with “Use your `verify-draft-change`
   skill. Second pass.”
3. Check each verdict against the open draft at the reviewed commit. The
   reviewer returns fixable first-pass findings privately. On the final pass,
   check the request for review on GitHub and any posts for unresolved findings.
   Clean verdicts stay private.

**Constraints** You MUST stop after the second pass. A missing draft, moved
head, incomplete review or missing required post blocks handoff because the
evidence must cover the current drafts.

**Outcome** Each required draft has a verdict at its current commit or the
person knows exactly what prevents verification.

**Next** Return first-pass fixable findings to `build` once, even under a
blocked verdict. Stop and report missing evidence. With verification complete,
enter `handoff` and include remaining findings.

### handoff

**When** The reviewed drafts can be presented or a repair has finished and
required merges are still outstanding.

**Steps**

1. At first handoff, present the drafts in merge order with their purpose,
   readiness, checks, findings, questions and what to inspect before marking
   ready. Open Important findings mean changes needed. Report unavailable
   invitations. Invite the person to review each new PR once in your final
   reply, even if the GitHub request was unavailable.
2. Check all required merges at handoff and again on a merge event. After a
   repair, follow the reply rules in `coordinate-pr-follow-up`. A successful
   automatic repair can end quietly.

**Constraints** You MUST leave marking ready and merging to the person.

**Outcome** Current PR records show what has landed and what remains.

**Next** Wait here while merges are owed. Route actionable feedback or CI
repairs to `coordinate-pr-follow-up`. Finish when all required PRs merge
or the person explicitly accepts a narrower result.

## Examples

- “Is this already fixed?” A matching fix with evidence ends intake.
- “Implement the approved spec.” Check the approval and head, then build
  directly. One fixable review can lead back to build and then review.

## Troubleshooting

After an interruption, check prior assignments, reports and current heads.
If the draft was confirmed and review has yet to start, begin the first pass.
If a call failed after a possible push, report the uncertainty and stop.
Repeating the build could duplicate published work.
