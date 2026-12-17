<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oxleaf/cms/main/docs/brand/oxleaf-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/oxleaf/cms/main/docs/brand/oxleaf-logo.svg" alt="Oxleaf" width="260">
  </picture>
</p>

<h3 align="center">Agent skills for every Oxleaf repository.</h3>

<p align="center">
  <a href="https://oxleaf.dev">Website</a> ·
  <a href="https://github.com/oxleaf/cms">Oxleaf CMS</a> ·
  <a href="https://github.com/oxleaf/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/oxleaf/skills/issues/new/choose">Report an issue</a>
</p>

<p align="center">
  <a href="https://github.com/oxleaf/skills/actions/workflows/ci.yml"><img src="https://github.com/oxleaf/skills/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4A2416" alt="MIT license"></a>
</p>

## About Oxleaf skills

Agent skills shared by the [Oxleaf](https://github.com/oxleaf/cms) repositories, so every
contributor's agent works the same way, whether it is Claude Code, Codex or another agent that
reads `.agents/skills`.

| Skill                                                | What it covers                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`git-conventions`](skills/git-conventions/SKILL.md) | Branches, Conventional Commits, pull requests, review replies and changelogs |

## The standard set

Every Oxleaf repository has the same agent setup: `AGENTS.md`, a `CLAUDE.md` that holds only
`@AGENTS.md`, the skills in `.agents/skills/` and one link per skill in `.claude/skills/`. Which skills
a repository installs depends on what it is:

| Repository                    | Skills                  | Source                                                         |
| ----------------------------- | ----------------------- | -------------------------------------------------------------- |
| Every Oxleaf repository       | `git-conventions`       | `oxleaf/skills`                                                |
| A repository with Rust code   | `rust-best-practices`   | `apollographql/skills`                                         |
| A Laravel Rust app or package | the Laravel Rust skills | `laravel/rust` at the tag of the `laravel-rust` version in use |

```sh
npx skills add oxleaf/skills -p -s git-conventions -a claude-code -a codex -y --no-telemetry
npx skills add apollographql/skills -p -s rust-best-practices -a claude-code -a codex -y --no-telemetry
npx skills add laravel/rust#v0.4.0 -p -s '*' -a claude-code -a codex -y --no-telemetry
```

A Vue site leaves out `inertia-frontend`, which is written for React pages. Where
`rust-best-practices` differs from the Laravel Rust skills, those win. On a bump of `laravel-rust`,
run the last line again with the new tag; `npx skills update` updates the other two.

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
