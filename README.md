# RepoKickoff

Describe your project to your coding agent and get a repository set up for it.

```text
You:    Use repokickoff to set up a repo for a booking app for local salons.
Agent:  Before I recommend a layout, I need a few answers about the product.
        Who uses it? Which parts? Who works on it? Which framework?
You:    Use the recommendations. Private repo, no license for now.
Agent:  Layout: a single repo. [shows the file tree] Shall I go ahead?
You:    yes
Agent:  Your starter app is in salon-booking/. Install, build and lint passed.
```

Shortened from a real run in Claude Code. [See the full walkthrough](examples/salon-booking.md).

## Quick start

Install the skill once for all your projects (needs Node.js):

```bash
npx skills@latest add harshavardhanck123/repokickoff -g
```

Then open your coding agent in the folder where you want the project and prompt it:

```text
Use repokickoff to set up a repo for <your idea>.
```

## Why

Many people want to build something with AI tools but don't know how to structure the repo: monorepo or polyrepo, which folders, which config files. RepoKickoff is an agent skill that asks a few questions, recommends a layout and generates a starter repo for your use case.

> **Status: early development.** One path has been tested end to end: a single Next.js repo in Claude Code. The monorepo and polyrepo paths and other agents are untested.

## How it works

1. **Interview:** the agent asks about your idea, team, apps and stack.
2. **Recommend:** it proposes a single repo, monorepo or polyrepo and explains why.
3. **Confirm:** you review the planned file tree.
4. **Generate:** it runs the stack's official scaffolding tool and adds the templates.
5. **Verify:** it checks for unfilled placeholders and runs the install and build.

## Project layout

```text
skills/repokickoff/
  SKILL.md        Instructions the agent follows
  templates/      Starter files: common, monorepo, polyrepo
examples/         Walkthroughs of real runs
```

## Roadmap

- [ ] Stack-specific templates (Next.js, FastAPI and others)
- [ ] Tested monorepo and polyrepo examples
- [ ] CI workflow templates
- [ ] Testing across more coding agents

## Contributing

You don't need to write code to help. Trying the skill and reporting what confused you, improving the docs, triaging issues and translating guides all count. Start with a [good first issue](https://github.com/harshavardhanck123/repokickoff/contribute) or read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
