---
on:
  github:
    pullRequestReview:
      action: submitted
      labels: missions
      state: [changes_requested, commented]
---

A person left a review. Consult `coordinate-pr-follow-up` and give the author
the review link.
