---
name: publish-pr
description:
  Publishes a new draft or updates an existing PR on its branch. Covers spec
  location and risk, linked changes, verification evidence and merge order.
---

# Publish a draft or update a pull request

Before pushing, inspect the full diff and check the formatting, lint, build and
affected test results. Run missing checks and repeat affected ones after edits.
CI runs the rest. Prose, static data or configuration without a behavior change
need no new test.

When publishing to an existing PR, check out its branch and keep its base. For
new work, push to `missions/<short-slug>-<issue>`, with a Linear identifier in
lowercase, or `missions/<short-slug>` without an issue. Target the branch you
started from. Omit the base for the repository's default branch.

Use `git push`. Other agents see only pushed commits. GitHub signs them and
moves HEAD to the new SHAs. If the remote branch has commits you lack, rebase or
merge it and push again. Report a non-mechanical conflict or a refused push. Add
`missions` before the first push to an adopted PR and as soon as a new PR
exists.

For a proposal, publish one spec on one labelled draft even when it covers
multiple repositories. For other changes, open one labelled draft per changed
repository or update its existing PR. Link related drafts and state their merge
order. Preserve the draft status of existing PRs.

## Description

Fill the applicable sections of the repository's PR template, in
`.github/PULL_REQUEST_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE/` or the
root. Otherwise lead with the problem and outcome, then verification. Keep a
small fix to one or two short paragraphs. Use at most eight lines of prose and
three outcome bullets. Omit inventories of files, functions and commits.
Preserve human-written sections when updating a PR.

For dependency updates, include the upgrade evidence from the scan.

## Spec drafts

Leave code and tests unchanged. Rate the risk of shipping the proposed behavior.
Privacy, authentication, permissions, payments, migrations, deletion, secrets,
deployment configuration, concurrency and effects a revert cannot undo are high
risk at any size. Other changes are routine. Flag uncertainty.

For a correction, reread the committed spec and current PR comments. Update the
same file on the same PR. Return the new commit to the coordinator and stop
before requesting review.

For a new proposal, commit only `docs/specs/<issue>-<short-slug>.md`, using the
GitHub issue number or Linear identifier. Without an issue use
`docs/specs/<short-slug>.md`. Title the draft `spec: <title>`. Summarize the
proposal and reference any issue without a closing keyword. Open no issue. The
host attaches the PR to a Linear issue.

For a new routine-risk spec, request GitHub review from the requester.
For a high-risk spec, return the labelled draft for independent assessment.
Report the PR, exact commit, risk rating and reason, decisions, assumptions
and open findings. Stop before implementation.

## Implementation drafts and fixes

For a new implementation, return the draft to the coordinator. The independent
reviewer requests human review after verification. This also applies when
building on an approved spec branch.

Request review yourself only after pushing a correction the person asked for
on an already delivered change. Skip invitations for automatic repairs and
revisions during independent verification.

Include the following evidence outside the prose limits.

List each numbered spec criterion or the criteria you worked to. Mark verified
passes `[x]` and failures and unverified items `[ ]`. Give each its status
(`passed`, `failed` or `unverified`) and test or manual evidence. Explain any
missing check and name the command that would verify it. Name deviations. The PR
body must stand alone.

On the last PR in merge order, link a resolved issue with `Closes #N`,
`Closes owner/repo#N` across repositories or `Fixes ENG-123` for Linear. Use a
non-closing reference such as `Refs ENG-123` for partial work.

Report each PR, the pushed SHA, what changed and why, criteria outcomes,
decisive checks and regression evidence at that commit, deviations and remaining
limits. Include any proposed guidance or check for a repeated error.
