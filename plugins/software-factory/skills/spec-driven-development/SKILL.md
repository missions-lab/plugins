---
name: spec-driven-development
description: Clarify requirements and draft or revise a requested specification. Use for proposals with explicit decisions, risks and testable success criteria.
---

# Spec-Driven Development

## Specify

**Objective** — What are we building and why? Who is the user? What does success look like?

Start from the request, issue, previous findings and relevant code. If the
request is already satisfied, return the evidence. When revising a proposal,
read the existing draft and feedback and preserve decisions that still apply.

Look for scope boundaries when several capabilities are bundled together.

- The requirement names distinct capabilities with their own consumers or data (e.g. identity, billing, notifications, reporting)
- Acceptance criteria cluster into groups that could ship and be verified separately
- One capability could be cut or replaced without rewriting the others' requirements

Describe their boundaries and dependencies where they affect the design.

## Interview

- Surface assumptions and unresolved decisions together. Return any questions
  before drafting. Ask again only about decisions the answers introduce.
- Interview critically. Push back on vague expected behavior. Ask whether the
  approach corrects the cause or only the symptom. Raise trade-offs and
  alternatives the person did not consider.
- Never ask what the issue or the code already answers.
- For a bug, establish the exact expected behavior and constraints on the fix.
  For a feature, cover the main use case, edge cases, failure modes and existing
  patterns. For either, identify scope limits and rejected alternatives.
- When the person says proceed with questions open, take the most careful
  reading of each and record it as an assumption.

Once the open questions are settled or the person asks to proceed, write the
spec in this assignment. Keep it separate from implementation.

**Reframe instructions as success criteria.** When receiving vague requirements, translate them into concrete conditions:

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G connection
- Initial data load completes in < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

## Spec template

Make the proposal self-contained. Record the constraints and trade-offs.
Cite the code, conventions and policies behind real design decisions. Show an
interface contract where it helps. Leave the author's tool permissions and
command transcripts out of the design.

Scale the spec to the change. A small change can be mostly validation criteria.
For prose, include the proposed edit, relevant checks and a brief note on risk
and scope.

~~~markdown
# <Title>

## Summary
Who needs the change, what it does for them and why. One short paragraph.

## Product behavior
Numbered, testable user behaviors, with their edge cases.

## Technical design
How the area works today, the proposed changes and the data flow. Include code
references and interface contracts where they clarify the design.

## Decisions
Which options were considered, their trade-offs and why the chosen approach fits.

## Assumptions
Choices made without an answer, each marked as an assumption.

## Risks
What could go wrong, how it would be noticed, and how it is undone.

## Out of scope
What was excluded or deferred from this version, and why.

## Validation criteria
V1, V2 and so on. Give each a test name, command or visual check for the
expected result. Keep the numbers stable across revisions.
~~~

Omit a section that does not apply.

## Verification

- [ ] The expected behavior, scope and risks are clear.
- [ ] Success criteria are specific and testable.
- [ ] Assumptions and deferred ideas are explicit.
- [ ] A revision accounts for the requested changes and preserves unrelated decisions.
