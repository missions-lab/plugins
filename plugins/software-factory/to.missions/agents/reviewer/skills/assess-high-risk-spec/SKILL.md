---
name: assess-high-risk-spec
description:
  Assesses a new high-risk proposal before human approval. Posts the final
  assessment even when clean, then invites the requester. Excludes
  implementation and corrections requested by a person.
---

# Assess a proposed spec

Read the spec at the supplied commit. Check the outcome, testable criteria,
constraints, risks and open decisions against the request, evidence and
decisions so far. Flag infeasible promises and guarantees the person never
requested. Keep PR mechanics out of acceptance criteria. A test plan is enough
for a proposal.

On the first pass, if the author can fix anything, return all findings privately
to the coordinator and stop. Check the revision once more.

Post the final assessment on the draft even when clean. Then request the
person's review. Return the verdict, commit, assessment link and invitation
result. Approval belongs to the person.
