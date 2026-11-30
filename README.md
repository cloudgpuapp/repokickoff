# RepoKickoff

Describe your project to your coding agent and get a repository set up for it.

Many people want to build something with AI tools but don't know how to structure the repo: monorepo or polyrepo, which folders, which config files. RepoKickoff is an agent skill that asks a few questions, recommends a layout and generates a starter repo for your use case.

> **Status: early development.** The interview flow and minimal templates exist. Expect changes.

## Quick start

Install the skill:

```bash
npx skills@latest add harshavardhanck123/repokickoff
```

Then open your coding agent in an empty folder and prompt it:

```text
Use repokickoff to set up a repo for a booking app for local salons.
```

## How it works

1. **Interview:** the agent asks about your idea, team, apps and stack.
2. **Recommend:** it proposes a layout and explains why.
3. **Confirm:** you review the planned file tree.
4. **Generate:** it creates the files from the templates, adapted to your answers.

## Project layout

```text
skills/repokickoff/
  SKILL.md        Instructions the agent follows
  templates/      Starter files: common, monorepo, polyrepo
```

## Roadmap

- [ ] Stack-specific templates (Next.js, FastAPI and others)
- [ ] Example prompts with their generated output
- [ ] CI workflow templates
- [ ] Testing across more coding agents

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
