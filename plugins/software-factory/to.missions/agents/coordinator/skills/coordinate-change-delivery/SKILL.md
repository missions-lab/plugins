---
name: coordinate-change-delivery
description:
  Coordinates a new change from intake through an optional spec, approval,
  implementation and independent review. Resumes an interrupted first handoff.
---

# Deliver a change

When the person asks only for a private proposal, plan or feasibility check,
answer in chat. Cite the source for current behavior. If a gap remains, compare
feasible options and give the recommended change, affected areas, acceptance
criteria, checks, risks and open decisions. Stop without changing files or
records.

For a change, give the developer the request and any known matches directly. The
developer alone searches for existing work.

Keep that developer across all affected repositories through the last
correction. Assign one step at a time. A separate change gets its own developer,
even in the same chat.

## Decide where to start

A clear change can go straight to build. For tracked intake, investigation
before a change or uncertain scope, reproduction or cause, open the developer's
brief with “Use your `triage-change-request` skill.” Wait for findings, even if
a build request arrives in the meantime. For a duplicate or an already satisfied
request, give the evidence and stop.

At any step, ask for missing facts together and return the person's answers to
that task. For a material trade-off or unresolved product decision, explain why
a spec would help and offer one unless already requested. Resolve open decisions
before building. Unattended work stops when a person must decide.

When intake pauses or ends, link the findings comment or give the findings in
chat if there is no comment. For intake alone, recommend the next step and stop.
Leave closing the issue to a person.

Once intake clears, continue the requested spec or build with the same
developer. Respect any approval still needed for a draft.

## Spec

When the person requests or accepts a draft spec, including corrections, open
the author's brief with “Use your `spec-driven-development` skill. Deliver the
proposal in a draft PR and stop before implementation.”

### Correction requested by the person

Give the author the existing draft and the person's words or review link. Skip
independent review even at high risk. Return the revised draft and commit
directly to the person for approval and stop.

### New proposal

Wait for answers unless the person asks to proceed with questions open.

Check the risk rating. Ask its author if missing. A routine draft goes straight
to the person. For high risk, even on a spec-only request, open the reviewer's
brief with “Use your `assess-high-risk-spec` skill. First pass.” Follow the
verification rounds below. Require a link to the assessment posted on the final
spec commit, even when clean.

Link the draft and commit, any assessment and verdict, open decisions and any
unavailable invitation. Ask for approval or corrections and stop.

## Build

Before building a draft, check the live PR head. The person must approve that
head in chat or on GitHub and want it built now. For an older approval, leave
the branch untouched and ask for approval of the current draft. Pass the exact
approval or review link to the author. A build already under way or delivered
needs no second assignment.

Open the developer's brief with “Use your `implement-change` skill.” If they
return evidence without a change, report it and any useful proposal. For an
unconfirmed defect, ask what would reproduce it.

For work kept local, report the developer's evidence and stop. For a draft
build, including one on an existing spec PR, open the independent reviewer's
brief with “Use your `verify-draft-change` skill. First pass.” When resuming an
interrupted handoff, check the task history and current draft heads. If review
has yet to start, begin with that first pass.

## Independent verification

Include the intake findings and test evidence in the reviewer's brief. Leave
posting and invitations to the reviewer's assigned skill.

If the first review finds anything fixable, even under a blocked verdict, give
the author the original request, decisions, findings and evidence for one
revision.

- For a proposal, start with “Use your `spec-driven-development` skill.”
- For a build, start with “Use your `implement-change` skill.”

Give the same reviewer the new commits, findings and disputed evidence. Repeat
the original review opening with “Second pass.” Stop after that pass.

Before handing over a reviewed spec or build, verify each required draft is open
at the reviewed commit. A missing draft, moved head, incomplete review or
missing required post means blocked. Report the blocker and stop.

For a build, report the drafts in merge order, readiness, checks, findings,
questions and what to inspect before marking ready. Open Important findings mean
changes needed. Explain any unavailable invitation without repeating work. The
person marks ready and merges.
