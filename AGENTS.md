# Working on claude-code-system

The root `skills/` and `agents/` folders are the source for the native Claude Code plugin.
Use `skills/skill-design/SKILL.md` for skill design and update the README index when adding
or renaming a component.

Before preparing a pull request, read `skills/repository-git/SKILL.md` and
`skills/release-version/SKILL.md`. Bump the plugin version in the same PR and validate with
`claude plugin validate . --strict`. The release workflow assigns the tag after integration.
