# Oxleaf skills

This repository holds the agent skills that every Oxleaf repository installs. Each skill is a
folder `skills/<name>/` with a `SKILL.md` in the [Agent Skills](https://agentskills.io/specification)
format: YAML front matter with `name` (the folder's name) and `description`, then the instructions.

- Keep a skill short and specific to how Oxleaf works. A general skill that already exists elsewhere
  is installed from its own source, not copied here.
- A skill here is public. Nothing in it may name a private repository, a client or an internal
  document.
- Follow `skills/git-conventions/SKILL.md` for branches, commits and pull requests.
- Write in English.

## Checks

CI validates every skill with `skills-ref`, the reference validator of the specification. Run it
before you push:

```sh
uvx --from skills-ref==0.1.1 agentskills validate skills/<name>
```
