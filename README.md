# craftsmanship

[![CI](https://github.com/Sagargupta16/craftsmanship/actions/workflows/ci.yml/badge.svg)](https://github.com/Sagargupta16/craftsmanship/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Seven skills that make an AI coding agent work like a careful engineer: plan before a big change, look before a risky command, prove it before saying done.

<p>
<picture>
  <source media="(max-width: 1011px) and (prefers-color-scheme: dark)" srcset="docs/readme/install-dark-phone.svg">
  <source media="(max-width: 1011px)" srcset="docs/readme/install-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/install-dark.svg">
  <img src="docs/readme/install-light.svg" width="880" alt="In a terminal, npx skills add Sagargupta16/craftsmanship finds and installs 7 skills: plan, guard, debug, verify, review, ship and audit. Later someone asks the agent: is the migration done? The verify skill loads. The agent ran the migration, verified the schema and tested the rollback before it says yes.">
</picture>
</p>

```bash
npx skills add Sagargupta16/craftsmanship
```

Works with Claude Code, Codex, Grok Build (formerly Cursor), GitHub Copilot, Gemini CLI and every other agent the [`skills`](https://github.com/vercel-labs/skills#supported-agents) installer knows.

**[How it works](#how-it-works) | [The skills](#the-skills) | [Install for your agent](#install) | [Philosophy](#philosophy) | [Contribute](#contributing)**

## How It Works

<p>
<picture>
  <source media="(max-width: 1011px) and (prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark-phone.svg">
  <source media="(max-width: 1011px)" srcset="docs/readme/how-it-works-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark.svg">
  <img src="docs/readme/how-it-works-light.svg" width="880" alt="Seven moments in the work of an agent, each with the skill that loads and the line it looks up. A feature touches six files: plan says a full written plan. It wants to run git push --force: guard says it overwrites remote history. The second fix did not work either: debug says stop and state your assumptions. It is about to say done: verify says run the migration, verify the schema, test the rollback. It reads its own change: review asks whether it breaks existing behavior. The pull request goes out: ship says last chance to catch secrets. A new repo is set up: audit says code without a license is all rights reserved.">
</picture>
</p>

1. **At the start** your agent reads only the name and the description of each skill.
2. **When a moment fits a description**, it loads that skill in full. You do not have to call it.
3. **The tables do the work.** They turn "verify it works" into a lookup: the kind of change on the left, what to check on the right.

## The Skills

| Skill | When It Activates |
|-------|-------------------|
| [**plan**](skills/plan/SKILL.md) | Implementing features spanning 3+ files, unclear requirements, or multi-step work |
| [**guard**](skills/guard/SKILL.md) | Git operations, handling secrets, or running destructive commands |
| [**debug**](skills/debug/SKILL.md) | A test fails, a bug is reported, or a fix did not work |
| [**verify**](skills/verify/SKILL.md) | Before claiming work is done, before opening a PR |
| [**review**](skills/review/SKILL.md) | Reviewing code changes, examining PRs, checking your own work |
| [**audit**](skills/audit/SKILL.md) | Setting up a new repo or auditing an existing one for hygiene issues |
| [**ship**](skills/ship/SKILL.md) | Preparing to ship -- opening a PR, cutting a release, deploying |

<details>
<summary><b>What a skill looks like inside</b></summary>

Each file is YAML frontmatter plus a markdown body written to be read by an agent mid-task. The tables are the load-bearing part -- they turn a vague instruction ("verify it works") into a lookup. [`skills/verify/SKILL.md`](skills/verify/SKILL.md) opens with a Change Type to Minimum Verification table, so an agent that just finished a database migration reads "Run migration, verify schema, test rollback" instead of guessing.

The `description` field in the frontmatter is what the agent matches against, so it names the triggers explicitly ("Use when completing a task, before claiming work is done, or before creating a PR"). The body is what the agent reads once triggered.

</details>

## Install

<details open>
<summary><b>Claude Code</b></summary>

```bash
npx skills add Sagargupta16/craftsmanship -a claude-code
```

The skills land in `.claude/skills/` of your project. They load by themselves; `/verify` calls one by name.

</details>

<details>
<summary><b>Codex</b></summary>

```bash
npx skills add Sagargupta16/craftsmanship -a codex
```

They land in `.agents/skills/`. Type `$verify` to [call one by name](https://developers.openai.com/codex/skills).

</details>

<details>
<summary><b>Grok Build (formerly Cursor)</b></summary>

```bash
npx skills add Sagargupta16/craftsmanship -a cursor
```

They land in `.agents/skills/`. The installer still lists it as `cursor`.

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

```bash
npx skills add Sagargupta16/craftsmanship -a github-copilot
```

They land in `.agents/skills/`.

</details>

<details>
<summary><b>Another agent, or several at once</b></summary>

```bash
npx skills add Sagargupta16/craftsmanship                      # asks which agents you use
npx skills add Sagargupta16/craftsmanship -a claude-code codex # two agents, no question about it
npx skills add Sagargupta16/craftsmanship -g                   # for all your projects
```

The installer asks before it writes, and lets you choose between links and real files. `-y` skips the questions, `--copy` takes real files. When an agent runs the command, it installs without asking. The [supported agents table](https://github.com/vercel-labs/skills#supported-agents) has every agent and the folder it reads.

</details>

<details>
<summary><b>Only some of the skills</b></summary>

```bash
npx skills add Sagargupta16/craftsmanship --list                              # see them first
npx skills add Sagargupta16/craftsmanship --skill plan                        # one
npx skills add Sagargupta16/craftsmanship --skill debug --skill verify --skill review
```

</details>

<details>
<summary><b>See, update, remove</b></summary>

```bash
npx skills list
npx skills update
npx skills remove verify
```

</details>

## Philosophy

Four rules run through the skills:

1. **Think first for big changes.** A plan for a 10-file feature costs 15 minutes; debugging the wrong implementation costs a day.
2. **Never claim done from tests alone.** Tests verify code correctness, not feature correctness. Actually run the thing.
3. **Reproduce before you theorize.** A bug you cannot trigger on demand is a bug you cannot confirm you fixed.
4. **Small reversible actions are free. Destructive actions need confirmation.** `rm -rf`, `git push --force`, `DROP TABLE` -- pause and confirm.

## Structure

<details>
<summary><b>Show the files</b></summary>

```
craftsmanship/
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── CLAUDE.md
├── LICENSE
├── .gitignore
├── renovate.json
├── .github/workflows/ci.yml
├── docs/readme/              the pictures above
├── scripts/build_pictures.py  draws them from the skills
└── skills/
    ├── plan/SKILL.md
    ├── guard/SKILL.md
    ├── debug/SKILL.md
    ├── verify/SKILL.md
    ├── review/SKILL.md
    ├── audit/SKILL.md
    └── ship/SKILL.md
```

</details>

Each skill is self-contained -- a single `SKILL.md` with YAML frontmatter and markdown body.

## Contributing

Issues and PRs welcome -- a new skill, a gap in an existing one, or a wrong claim to fix.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the proposal flow, the required frontmatter, the house format, and how to lint a skill before opening a PR.

## Also By This Author

- [`sagar-dev-skills`](https://github.com/Sagargupta16/claude-skills) -- Claude Code plugin marketplace with skills, hooks, agents, and commands
- [`claude-cost-optimizer`](https://github.com/Sagargupta16/claude-cost-optimizer) -- Grades a Claude Code setup, prices its usage, and explains what drives the cost

## License

MIT. See [LICENSE](LICENSE).
