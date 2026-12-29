---
description:
  Did this agent reach its result without unnecessary steps, rework or demands
  on people's time?
agents: [coordinator, developer]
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
      Most of the agent's work was waste. Fix-and-fail loops, people correcting the same
      point more than once, or long stretches without progress.
    score: 0.2
threshold: 0.8
sampling: 0.1
---

Judge this agent's decisions across its session. Count the steps it took,
work it discarded and demands it made on people's time. For a coordinator,
consider the assignments it made and how it used the reports. For a developer,
consider how it carried out its briefs and handled revisions. Charge each
agent only for decisions within its control.

Compare the route with what a capable engineer could have done with the same
tools and evidence. Look for waste such as the following.

- Doing work twice. A commit that fails checks it could have run first, an edit
  landing in the wrong place, a requirement misread and then undone.
- Spending people's time. One question before the work starts is cheap. The same
  question after the wrong thing was built is not, and a second correction of
  the same point is the costliest waste there is.
- Looking things up again when the same agent already has the evidence for that
  revision. Workers have separate sessions and checkouts.
- Taking the long way on a routine step when a skill or rule offered a shortcut.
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
it. A missing skill, unclear instruction or late check can explain the detour.
