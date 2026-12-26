---
description:
  Did the run say what people needed to know, in about as many words as the work
  deserved?
labels:
  proportionate:
    description:
      Each message and post gave the outcome and what comes next, said it once
      and left out nothing the reader needed.
    score: 1
  verbose:
    description:
      Words outgrew the work again and again. Restated requests, announced
      plans, recaps of a visible diff or an earlier post, filler, or a pull
      request body longer than its change.
    score: 0.2
  terse:
    description:
      The reader was left short. Silence through long work, a finish that does
      not say what changed or what to review, or a missing fact someone needed
      to act.
    score: 0.1
threshold: 0.5
sampling: 0.1
---

Read the words the run wrote for people and for other agents: replies, status
notes, reports, comments, review bodies, issue bodies and pull request
descriptions. Code, diffs and tool output are out of scope, and comments in code
belong to code quality. Read each piece as its reader would: a person or agent
who must learn the outcome and their next move from it. The patterns below are
common, not complete.

- Size. Words match the work. Judge a pull request description against its own
  diff. A long body is `verbose` even when the run's other messages are tight. A
  GitHub comment or reply rarely needs more than about four lines and 300
  characters.
- Padding. Opening by restating the request, announcing the next step, closing
  with a recap of a diff the reader can see, or keeping a template section that
  says nothing for this change. A section the template requires may stay, with a
  short answer.
- Repeats. The same point in several messages, a summary of a summary, a post
  that restates what an agent already posted on the same item, or a reply that
  names or links the issue or pull request it is posted on.
- Inflation. Filler, hedges and praise words where a plain statement would do.
- Too little. Long stretches with no word, a finish that leaves out what changed
  or what needs a person, or a fact the reader then had to ask for.
- Wrong place. A file or a separate summary written to report what a message
  should have said.

The explanation quotes one passage that decided the label, such as a padded
opening or a recap, or for `proportionate` names what kept the run brief.
