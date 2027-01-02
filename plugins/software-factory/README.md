# Missions software factory

Software Factory is the default base plugin for Missions. Its root `plugin.json`
follows [Agent Plugins 1.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md). Any
compatible client can use the methods in `skills/`. The `to.missions` extension
supplies agent definitions, procedures, automations and scorers. Its
`formatVersion` selects the reader and `engine` specifies the compatible
Missions versions. The
[marketplace index](../../.claude-plugin/marketplace.json) points at this
directory.

Administrators can review the plugin in **Plugins → Browse** and confirm
the selection for the workspace or a single factory. Existing conversations
keep their starting revision. A failed update leaves the factory's active
revision and schedules intact.

## Agents and skills

The lead owns the conversation. It can start several independent workers from
the same agent definition and send each worker more assignments. Each agent's
`AGENT.md` sets its tools and standing instructions. Its `skills/` directory
holds procedures for what to deliver, what to publish and when to stop.
The plugin's top-level `skills/` directory holds methods any agent can use.

```text
plugin.json
to.missions/
  agents/
    lead/
      AGENT.md
      skills/coordinate-change-delivery/SKILL.md
    developer/
      AGENT.md
      skills/implement-change/SKILL.md
      skills/publish-pr/SKILL.md
  automations/
  scorers/
skills/
  spec-driven-development/SKILL.md
  test-driven-development/SKILL.md
```

| Agent        | Assigned procedure           | Job                                                                         |
| ------------ | ---------------------------- | --------------------------------------------------------------------------- |
| Lead         | `coordinate-change-delivery` | Take a request through intake, optional spec, build and independent review. |
| Lead         | `coordinate-pr-follow-up`    | Route feedback and repairs. Check all required PRs on merge.                |
| Lead         | `coordinate-security-scan`   | Coordinate a security assessment and dependency check.                      |
| Lead         | `coordinate-pr-review`       | Verify a requested review of an existing PR.                                |
| Lead         | `coordinate-research`        | Gather evidence and explain its limits.                                     |
| Lead         | `coordinate-ci-diagnosis`    | Distinguish diagnosis from a request to repair CI.                           |
| Lead         | `coordinate-incident`        | Coordinate investigation and recovery checks.                               |
| Developer    | `triage-change-request`      | Investigate and recommend a next step.                                      |
| Developer    | `implement-change`           | Build the change and correct internal review findings.                      |
| Developer    | `publish-pr`                 | Publish a draft or update the existing PR.                                  |
| Developer    | `address-pr-feedback`        | Respond to feedback on a delivered change.                                  |
| Developer    | `fix-pr-checks`              | Repair confirmed failures on the PR branch.                                 |
| Developer    | `update-dependencies`        | Check for safe upgrades and publish them when permitted.                    |
| Reviewer     | `verify-draft-change`        | Check a build independently before handoff.                                 |
| Reviewer     | `assess-high-risk-spec`      | Assess a new high-risk proposal before human approval.                      |
| Reviewer     | `review-pr-on-request`       | Review an existing PR when a person asks.                                   |
| Investigator | `diagnose-ci-failures`       | Explain failing checks and track recurring causes.                          |
| Investigator | `investigate-incident`       | Investigate an incident, verify recovery or write a post-mortem.            |

The auditor uses the shared `security-and-hardening` method directly and returns
an independent assessment.

For a draft spec, the lead asks the developer to use the shared
`spec-driven-development` method for the interview and proposal. The developer's
`publish-pr` sets the draft location, risk rating and review invitation rules.
When a person approves the current head and requests a build, the same developer
uses `implement-change` on that branch. A separate reviewer uses
`verify-draft-change` to decide which findings to publish.

The lead reports its current stage using the headings under
`## Stages` in its own skills. A stage can include several assignments or
a wait for a person. Simple answers need no stage.

For a standalone PR review, the lead assigns the reviewer directly. Feedback and
repairs on a delivered PR return to its developer. If a person requests both
review corrections and CI repairs, the developer uses both procedures in one
assignment and updates the same PR.

Git access defaults to `read`. Only the developer has `git: write` and can push
commits. The reviewer, investigator and auditor can fetch and run checks. Their
GitHub tools separately control actions such as posting reviews or filing
issues.

Workers also get skills from their checkouts. Each agent loads the skills it
needs in its own Eve session. The developer and investigator share
`reproduce-bug` for evidence of a reported failure. `writing-quality` guides
human-facing text. The `retro` skill is for requested retrospectives and
includes Matt Pocock's guide to writing agent instructions as a reference.

The CLI records upstream sources in `skills-lock.json`. Its hashes describe the
original downloads. The published directory includes the reviewed Markdown and
supporting files, including adaptations for this factory.

## Release

Update the version in `plugin.json` and check its engine range. Publish the
plugin files together on the marketplace branch. Administrators can refresh
the marketplace and review the new version before applying it.

## Third-party skills

Plugin skills and references include modified work from
[Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills),
[Matt Pocock's Skills](https://github.com/mattpocock/skills) and
[Vercel's Eve Software Factory](https://github.com/vercel-labs/eve-software-factory-template).
When copying these files into another project, retain the following notice:

```text
MIT License

Copyright (c) 2025 Addy Osmani
Copyright (c) 2026 Matt Pocock
Copyright (c) 2026 Vercel, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
