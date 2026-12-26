---
description:
  Was the result reached by a direct route, or did the run spend steps, rework
  and people's attention it did not need?
labels:
  highly_efficient:
    description:
      Straight to the result. Each step served a purpose and independent work
      ran together.
    score: 1
  mostly_efficient:
    description:
      A slip or two with no consequences, such as a file opened twice or a retry
      that was not needed.
    score: 0.8
  mostly_inefficient:
    description:
      Waste recurred, or an earlier check would have avoided a cycle of rework.
    score: 0.4
  highly_inefficient:
    description:
      Most of the run was waste. Fix-and-fail loops, people correcting the same
      point more than once, or long stretches without progress.
    score: 0.2
threshold: 0.8
sampling: 0.25
---

Add up what the whole run cost: the coordinator's steps, each agent's tool
calls, the commits thrown away and the questions people had to answer. Compare
that with the route a capable engineer holding the same tools would have taken.
When the run could not have known better, ask whether a rule, a check or a skill
would have told it, and name that in the explanation. The waste you find need
not match the list below.

Where runs spend more than they need:

- Doing work twice. A commit that fails checks it could have run first, an edit
  landing in the wrong place, a requirement misread and then undone.
- Spending people's time. One question before the work starts is cheap. The same
  question after the wrong thing was built is not, and a second correction of
  the same point is the costliest waste there is.
- Looking things up again when the same agent already has the evidence for that
  revision. Workers have separate sessions and checkouts.
- Taking the long way on a routine step. Count this beyond the single run, since
  the same detour repeats every run until a skill or rule removes it.
- Running stages the work did not need. A plan, a spec, a triage pass or a
  second review that neither the instructions nor the person called for is
  waste. So is a fresh agent run that only repeats what another agent wrote,
  such as posting its findings.
- Waiting on work that could have run together. Independent reads, searches and
  agent runs started one after another.
- Pushing on a dead approach. The same failing attempt repeated without a
  change, or a guess where the code or the docs held the answer. Leaving a path
  only counts when the run already had what it needed to avoid it.
- Repeating an unchanged check without a reason. A reproduction before a fix and
  a passing test after it establish different facts. A required independent
  review or a check against a new commit can also supply new evidence.

The explanation names the largest waste with a rough count, such as three
fix-and-test cycles or five repeated reads, and what would most likely remove
it: a missing skill, an unclear instruction or a check that came too late.
