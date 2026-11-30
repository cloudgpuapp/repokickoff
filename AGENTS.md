# RepoKickoff

An agent skill that generates starter repositories from a project description. Content is Markdown and template files; there is no build step.

- `skills/repokickoff/SKILL.md`: the workflow end users' agents follow. Keep it short and agent-neutral.
- `skills/repokickoff/templates/`: files used in user projects. Mark variable parts as `{{snake_case}}`.
- When templates change, update `SKILL.md` and `README.md` to match.
