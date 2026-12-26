---
on:
  github:
    pullRequestReview:
      action: submitted
      labels: missions
      state: approved
      paths:
        only: [docs/specs/**]
---

A review approved this draft spec. Consult `coordinate-change-delivery` to
decide whether to start a build.
