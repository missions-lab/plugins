# Missions plugins

This is the default plugin marketplace for [Missions](https://missions.to).
The [catalog](.agents/plugins/marketplace.json) lists plugins in this repository.

## Software Factory

[Software Factory](plugins/software-factory) takes an issue from triage through
implementation, independent review and pull request feedback. It includes a
coordinator, four workers, shared skills, role-specific procedures, automations
and scorers.

In Missions, open **Plugins → Browse**. Choose **Review** on a listing to
inspect its files and permissions before confirming. Open a project's Plugins
page to apply a selection only to that project. Refresh the marketplace to see
new releases. Existing chats keep the revision they started with.

## Publish a plugin

1. Create `plugins/<name>/plugin.json` using the
   [Agent Plugins manifest](https://agent-plugins.org/plugin-authors/manifest).
2. Put shared skills in `skills/<skill-name>/SKILL.md` within the plugin.
3. For a Missions factory, declare `extensions["to.missions"]` and add a
   coordinator in `to.missions/agents/coordinator/AGENT.md`. See the
   [Software Factory manifest](plugins/software-factory/plugin.json) and
   [role definitions](plugins/software-factory/to.missions/agents).
4. Add an entry to [marketplace.json](.agents/plugins/marketplace.json).
   Use a unique name and a path relative to the repository root.
5. Publish the files and index together. Missions reads each relative entry
   at the same commit as the index.

To maintain a separate catalog, use the same structure in your own repository.
In Missions, open **Plugins → Browse → Manage marketplaces** and enter its
GitHub owner and repository name.

## License

[MIT](LICENSE). See the [third-party notices](plugins/software-factory/README.md#third-party-skills)
for the included skills.
