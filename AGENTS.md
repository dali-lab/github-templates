# Working in this repo

Instructions for AI agents, and useful for people too. Keep this file short and current: when a command, tool, or convention changes, change it here in the same pull request.

If you find [brackets] below, this file isn't filled in yet. Offer to fill them in with the person: read the repo first, then ask only about what you can't find.

## The project

[What this is, who the partner is, and who uses it, in two or three sentences.]

- Designs: [link to Paper or Magic Patterns]
- DALI OS project: [link]
- Live app: [link]

## Stack

[Language, framework, database, and hosting, with the main folders and what goes in each.]

## Commands

```bash
[install]
[run locally]
[test, lint, and type check: run these before opening a pull request]
```

## Conventions

[Code style, naming, and anything a newcomer gets wrong.]

## How the lab works

These are the same in every DALI project. The `dali` plugin ([dali-lab/dali-plugins](https://github.com/dali-lab/dali-plugins)) has the detailed skills.

- **Secrets** live in the lab's Vaultwarden (https://vaultwarden.dalilab.app). Locally they go in `.env`, which git must ignore. Never put a secret in code, a commit, a pull request, or chat.
- **Hosting** is Fly.io, and **databases** are Neon Postgres, unless this file says otherwise.
- **Changes** go on a branch from an up-to-date default branch, then through a pull request that fills in the template. Don't push to the default branch.
- **Ask first** before deploying, running a migration on production, changing production data, or deleting anything.
- **Partner and user data** stays out of the repo, issues, and pull requests. Use made-up data for examples and tests.
