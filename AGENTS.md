# Skills Repo Instructions

## Slash-menu names

For new skills, use the lowercase, hyphenated skill folder name as the `name` in `SKILL.md` and as `interface.display_name` in `agents/openai.yaml` when present. For example, use `discover-your-genius` without a leading slash. Article and README titles can still use title case.

## Installing skills from this fork

After changing a skill, raise its version in `<skill>/.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json`; installed plugins only update when the version changes. Then update the plugin from the `skillsdm` marketplace, and update shared copies through Skills Manager.

Do not run `scripts/install-skills.sh` or its `--install-hooks` option. It copies with `rsync --delete` into skill folders that Skills Manager and the marketplace own.
