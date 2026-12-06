# Agent Skills

Reusable workflows for coding agents that support the [Agent Skills format](https://agentskills.io/specification).

| Skill | Workflow |
| --- | --- |
| [KMP Dependency Updates](skills/kmp-dependency-updates/SKILL.md) | Review or update Kotlin Multiplatform dependencies and verify the affected targets. |

## Use across projects in Codex

Clone the repository and link the skill into your user-level skills directory on macOS or Linux.
Run only the link commands if you already have a checkout.

```sh
git clone https://github.com/AntonUdovychenko/agent-skills.git
cd agent-skills
```

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/kmp-dependency-updates" "$HOME/.agents/skills/"
```

Keep the checkout at that location. Updating the checkout updates the linked skill in every project. If Codex doesn't list the skill, restart it. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills)

Try `Use $kmp-dependency-updates to audit outdated libraries without editing files.`

For another agent, follow its installation instructions using the whole skill folder. Keep repository-specific build commands and policies in the projects that use the skill.

## License

[MIT](LICENSE)
