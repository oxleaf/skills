# Oxleaf skills

Agent skills shared by the [Oxleaf](https://github.com/oxleaf/cms) repositories, so every
contributor's agent works the same way, whether it is Claude Code, Codex or another agent that
reads `.agents/skills`.

| Skill                                                | What it covers                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`git-conventions`](skills/git-conventions/SKILL.md) | Branches, Conventional Commits, pull requests, review replies and changelogs |

## Use them in a repository

The Oxleaf repositories already include these skills. To add them to another repository:

```sh
npx skills add oxleaf/skills
```

The [`skills`](https://www.npmjs.com/package/skills) CLI copies each skill into `.agents/skills/`,
links it for the agents you choose (such as `.claude/skills/` for Claude Code) and pins the commit in
`skills-lock.json`. `npx skills update` brings a repository up to date.

## Contributing

The rules of [oxleaf/cms](https://github.com/oxleaf/cms/blob/main/CONTRIBUTING.md) apply here too.

## License

[MIT](LICENSE)
