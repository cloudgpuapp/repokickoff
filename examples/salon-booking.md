# Walkthrough: a booking app for local salons

A real run of RepoKickoff in Claude Code 2.1.332 on Windows. The agent's replies are summarized. Results vary between agents, models and scaffolding tool versions.

## 1. Prompt

```text
Use repokickoff to set up a repo for a booking app for local salons.
```

## 2. Interview

The agent wrote no files. It asked four questions and recommended an answer for each:

| Question | Recommendation |
|---|---|
| Who uses it? | Customers book appointments; staff manage services, hours and calendars |
| Which parts? | One responsive web app with its API built in |
| Who works on it? | One person or a small team, releasing together |
| Which framework? | TypeScript, Next.js and PostgreSQL |

Reply:

```text
Use the recommendations. Private repo, no license for now.
```

## 3. Plan

It recommended a **single repo**, because there is only one deployable part, showed the file tree, listed what it would not do and asked for approval.

Reply: `yes`

## 4. Result

```text
salon-booking/
├── .env.example
├── .gitignore
├── AGENTS.md
├── README.md
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── package-lock.json
├── tsconfig.json
├── public/
└── src/app/
```

The first attempt stopped because the session had not been allowed to run the scaffolding command. After permission was granted, install, build and lint passed.

## What you don't get yet

No booking features, database library, schema or test runner. It is a starting point.
