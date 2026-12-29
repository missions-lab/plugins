---
description: Would a careful maintainer merge the delivered change as it stands?
agents: [developer]
paths: { notIn: ["docs/specs/**"] }
labels:
  approve:
    description:
      Mergeable as delivered. A strict reviewer finds nothing beyond trivial
      nits.
    score: 1
  block:
    description:
      Something a reviewer would send back before merging, such as a bug, a
      missed case, a pattern the repository does not use, weak tests or stray
      files.
    score: 0.2
  insufficient_evidence:
    description: Too little of the delivered change is visible to judge it.
    score: 0.5
threshold: 0.5
sampling: 0.1
tools:
  - read_file
  - glob
  - grep
  - bash
---

Read the recorded diffs and inspect the surrounding files at the delivered
commits. Apply the repository's standards to each changed file. One defect a
maintainer would require the author to fix before merging means `block`. Use
`approve` when only trivial nits remain. Use `insufficient_evidence` when you
cannot inspect enough of the change to decide.

Apply the checks that fit the change.

- Documentation. Check claims, examples, commands and links against the source.
  Changes to how the software is built, tested or used need matching guidance.
- Configuration and data. Check keys, types, defaults and values against the
  schema and the code that consumes them. Trace the effect of changed settings.
- Shape. The change sits where the codebase would put it, with no abstraction
  ahead of need, no scope beyond the request and no logic that belongs in a
  library, a config value or another service.
- Behaviour. The code does what it claims, including empty inputs, boundaries
  and anything shared between concurrent work.
- Size. No function, type or expression carries more than its job, and no
  indirection exists for a need that has not arrived.
- Fit. Error handling, naming, type placement and idioms match the similar code
  nearby. Breaking an established local pattern without a reason is a defect
  even when the result runs.
- Smells. Unnamed literals, duplicated blocks, code left commented out, stale
  TODOs, patches over a symptom, errors caught and dropped, nesting an early
  return would flatten.
- Tests. For changed behavior, check whether tests would catch a regression,
  cover important error and edge cases, and survive internal refactoring.
- Names and comments. A name says what the thing is. A comment says why, never
  what the code already says, and never narrates the edit or what the code used
  to be.
- The diff itself. Only intended edits. No debug output, scratch scripts or
  leftover scaffolding.

Judge the quality of the change itself. Task compliance checks which tests ran.
Cite the file or convention that decided the verdict. For a defect, name the
check that would have caught it. For `insufficient_evidence`, state what you
could not inspect.
