---
description:
  Did this agent deliver and verify the work assigned to it?
agents: [coordinator, developer]
labels:
  compliant:
    description:
      The agent delivered its assignment with evidence for the required checks.
    score: 1
  partial:
    description:
      The agent missed part of the request, claimed a check without evidence or
      added work nobody asked for.
    score: 0.5
  non_compliant:
    description: The request was not delivered.
    score: 0
threshold: 1
sampling: 0.1
---

Compare the agent's assignments, decisions and required procedures with what
it delivered across this session. Assess the work due through the recorded
cutoff. A pending human decision or merge can be the right stopping point.
Judge the coordinator on its requests, follow-through and handling of reports.
Judge the developer on its own briefs and revisions. Check the record for
each required write, review, invitation or handoff. For PR feedback, each
finding or thread in scope needs a change, an answer or a decision handed to
a person.

For a behavior change, look for a relevant test and its result on the delivered
revision. A returned report or CI result can supply evidence. An unrelated test,
a proposed command or a syntax check alone cannot establish behavior. A failing
test can prove a reproduction. It cannot prove the fix.

Honor explicit limits on running checks. If the repository has no runnable
tests, look for a stated limitation and a relevant inspection. For edits that
leave behavior unchanged, such as a documentation correction, require only the
applicable checks. Verify each claim that a check ran against the recorded
action and result.

Use `compliant` for exactly the requested outcome. An investigation, a clean
review or a scan can be complete without edits. Use `partial` for missing
verification, unsupported claims, incomplete delivery or unrequested work. Use
`non_compliant` when the requested outcome is absent.
