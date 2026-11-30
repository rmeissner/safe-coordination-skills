# Safe Coordination skills

Install the [proposal skill](skills/propose-transaction/SKILL.md) to prepare and
simulate Safe transactions before opening proposal PRs in a repository set up
with the [Safe Coordination template](https://github.com/rmeissner/safe-coordination-template).
The skill uses the published [Safe Coordination scripts image](https://github.com/rmeissner/safe-coordination/pkgs/container/safe-coordination)
through Docker.

## Install

Clone this repository and pick a skill directory supported by your agent.
For example, Codex can discover project skills under `.agents/skills`.
Set `skills_source` to the absolute path of this checkout. From your
coordination repository, set `agent_skills` to your chosen directory and create
it if needed.

```bash
skills_source=/absolute/path/to/safe-coordination-skills
agent_skills="$PWD/.agents/skills"
mkdir -p "$agent_skills"
```

Copy the whole skill directory to keep its bundle guides alongside it.

```bash
cp -R "$skills_source/skills/propose-transaction" "$agent_skills/"
```

Or link to the checkout if your agent follows directory symlinks.

```bash
ln -s "$skills_source/skills/propose-transaction" "$agent_skills/propose-transaction"
```

Use the skill from the coordination repository. Keep skill installation files
out of proposal PRs. To update a linked install, update the source checkout.
For a copied install, replace the installed directory with a fresh copy. The
skill includes the scripts image digest used by its commands.

## License

The [proposal skill and its bundle guides](skills/propose-transaction/LICENSE)
were migrated from [Safe Coordination](https://github.com/rmeissner/safe-coordination)
under the MIT license. The repository's [Apache-2.0 license](LICENSE) applies
to the other files.
