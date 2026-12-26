# Software factory content

This directory contains the Software Factory plugin for Missions. Root
`plugin.json` declares the Missions extension. All `agents/`, `automations/` and
`scorers/` paths below are relative to `to.missions/`. Shared methods stay in
the top-level `skills/`. Preserve their behavior when changing packaging.

## Ownership

- **Automations** declare triggers, execution settings and the initial message.
  Point to the relevant procedure instead of repeating its decisions.
- **The coordinator** chooses who acts next, collects decisions and checks the
  result. Put routing specific to one kind of work in its coordinator skill. A
  project can append instructions. The coordinator cannot be a worker.
- **Agents** declare tools and connections in `agents/<role>/AGENT.md`. Keep
  instructions that apply across the role's assignments here.
- **Role procedures** define the outcome of an assignment, what the agent may
  publish and when to stop. Write each for the agent doing the work.
- **Shared methods** explain how to do the work. Prefer a maintained upstream
  method when it fits. Replacing a method should leave routing, approvals and
  publication decisions unchanged.
- **Scorers** assess the work delivered. Select by role or changed paths when
  the measure only applies to particular work.

Missions owns the agent and coordinator execution protocol. Avoid duplicating
it in the plugin. Git hooks do not run in the sandbox. Browser and desktop access
are opt-in agent capabilities in the worker sandbox. Existing skills supply
the method. Captures stay outside the checkout. Use `drive__save` to return them
to the chat. The plugin auditor, developer and reviewer list `browser`. Custom
agents can also use `computer_use`.

## Skills

Name each role procedure for the job it does, using a verb and an object.
Describe when it applies and the result it delivers. When two assignments look
alike, say which one belongs here. Keep stages of the same assignment together.
Give distinct outcomes their own procedures.

Put role procedures in `agents/<role>/skills/<name>/SKILL.md` and shared methods
in `skills/<name>/SKILL.md`. Keep supporting files beside the manifest. Each
skill's published directory must contain every supporting file it needs.
Missions discovers skill bodies and their supporting files automatically. Eve
installs those files and provides `eve__skill` for on-demand loading. A worker
reads the skill named in its brief from its own catalog. Agents read references
with sandbox tools. Skills keep their upstream formatting, so the formatter
ignores the folder.

A role always sees the skills in its own folder. Shared skills and, for workers,
skills in their checkouts are available by default. The optional `skills` list
filters those two sources. Use a shared name or `owner/repo:skill`. An empty
list keeps only the role's own skills. Do not list local procedures in the
header. Each skill name is unique in the project.

Leave the default roles' lists unset. Keep upstream methods under their original
names in `skills/`. If a method already covers the assignment, name it directly
in the brief, as with `spec-driven-development`. The worker reads its supporting
methods in its own session. A shared skill's `deferred` flag affects discovery
for every role.

### Upstream skills

Use the skills CLI to manage `skills-lock.json`. Its commits and hashes describe
the original downloads from `addyosmani/agent-skills` and `mattpocock/skills`.
The plugin ships the reviewed files in `skills/`. Preserve upstream content and
formatting except for the adaptations below.

From `plugins/software-factory`, restore a clean baseline before an update.

```sh
work=$(mktemp -d)
cp skills-lock.json "$work/"
(
  cd "$work" || exit 1
  npx -y skills@1.11.0 install --frozen-lockfile --agent universal || exit 1
  cp -R .agents/skills before
)
```

Choose the upstream commit and skills to add or update. Repeat `--skill` for
more names from the same source. For example, to update the testing skill, set
`revision` to the chosen commit and run the following.

```sh
(
  cd "$work" || exit 1
  npx -y skills@1.11.0 add "https://github.com/addyosmani/agent-skills/tree/$revision" \
    --skill test-driven-development --agent universal --copy --yes || exit 1
  git diff --no-index -- before .agents/skills || test "$?" -eq 1
)
```

Review the upstream diff. For each locally adapted file, merge our changes into
the new download in the temporary directory. Inspect the result and resolve any
conflicts there.

```sh
file=test-driven-development/SKILL.md
git merge-file "$work/.agents/skills/$file" "$work/before/$file" "skills/$file"
```

Replace each updated skill directory with the reviewed directory from
`$work/.agents/skills/`, including `references/shared/`. Remove obsolete copies
of supporting files. Apply the `retro` packaging below for Matt's guides. Copy
`$work/skills-lock.json` into the plugin and run validation. To retire a skill,
remove its directory, lock entry and explicit references.

### Deliberate adaptations

- `spec-driven-development` keeps Specify with a batched interview and a
  proportional template covering risks and verifiable criteria. Omit the
  separate capability map, approval sequence and build directions.
- `planning-and-task-breakdown` keeps sequencing, sizing and verification. Use
  session to-dos for execution. Avoid extra plan files, tracker writes and
  approval rounds.
- `code-review-and-quality` supplies inspection techniques. Leave severity,
  verdicts, invitations and posts with the reviewer. Omit mandatory mutations,
  model selection, cleanup tickets and rules about splitting PRs.
- `test-driven-development` uses the available browser tools. The worker writes
  its own reproduction test because it cannot delegate further.
- `git-workflow-and-versioning` changes only the description. Reserve it for Git
  questions. Routine draft publication uses `publish-pr`.
- `retro` is deferred and uses the supplied session evidence. Package Matt's
  `writing-for-agents` and `SKILL-MECHANICS.md` under `retro/references/` as
  `writing-for-agents.md` and `skill-mechanics.md`. Keep the two guides’
  Markdown links relative to each other. Use `read_file` to read the guide.

## Validation

Check that the catalog entry resolves to this directory and the manifest
matches the supported Agent Plugins schema. In a Missions test project,
review the plugin, exercise changed assignments and verify skill calls,
outputs and external effects. For upstream updates also check the lockfile
against the downloaded skills and review each adaptation.
