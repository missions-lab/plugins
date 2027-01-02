---
name: coordinate-pr-review
description:
  Coordinates a standalone review of an existing PR. Returns a private
  assessment when requested or verifies the submitted review at the current
  head. Excludes verification before our first handoff.
---

# Review a pull request

## Overview

Use this when the requested result is a review. For our unfinished first
handoff or a high-risk proposal use `coordinate-change-delivery`. For changes
requested by a review use `coordinate-pr-follow-up`.

## Parameters

- **pull_request** (required) The repository and PR number.
- **request** (required) The person's review request.
- **private** (optional) Submit the review on GitHub unless asked for a
  private assessment.

**Getting inputs** Check the request, live PR and prior handoff. Ask for the
target or unclear publication instructions together before proceeding.

## Stages

### review

**When** A person asks for a standalone review, including a draft PR.

**Steps**

1. Verify the current head. Open the reviewer's brief with “Use your
   `review-pr-on-request` skill.” Include the exact request, commit and
   publication instructions.
2. Verify the verdict and commit against the live PR. For a public review,
   require a link to the submitted review at the current head, even when clean.

**Constraints** You MUST keep a private assessment in this conversation.
Leave the reviewer list unchanged. Summarize findings only outside that PR.

**Outcome** A private verdict or a verified public review link covers the
requested commit.

**Next** Give the verdict, commit and any required link. Finish the standalone
request when delivered. A moved head, incomplete review or missing required
post means blocked.

## Examples

“Review this PR privately.” Return the assessment in chat without writing
to GitHub. “Review this PR.” A clean review still gets submitted.

## Troubleshooting

If publication is uncertain, check for the submitted review and commit
before retrying. Report a changed head or missing evidence and stop.
