# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Engineering-discipline skills (`skills/<name>/SKILL.md`) for any agent that reads the SKILL.md format. Public, MIT, Markdown only. `npx skills add sagargupta16/craftsmanship` reads this repo straight from GitHub, so a commit on `main` is a release: there are no tags, and CHANGELOG entries are dated, not versioned.

## Run and check

Nothing to build. The check that must pass is the pinned `skillcheck lint ./skills` step in `.github/workflows/ci.yml` (the command is in [CONTRIBUTING.md](CONTRIBUTING.md)); CI also runs a lychee link check over every Markdown file. Whether a skill fires on its trigger is checked by hand: install it into an agent.

## Not visible in the code

- `renovate.json` extends the shared preset, which auto-merges, so GitHub Action bumps reach `main` with the two `ci.yml` jobs as the only gate.
- Renovate cannot read the `skillcheck` version inside the `npx` call. Bump it by hand, in `ci.yml` and `CONTRIBUTING.md`.
- `docs/readme/*.svg` are drawn by `python scripts/build_pictures.py`, which reads the skill files and stops when a line it shows is no longer in them. Run it after changing a table it quotes; never edit the SVGs.

## Gotchas

- `verify` and `ship` here share their names with the user skills in `~/.claude/skills/`. Check which path you are editing.
- A bare three-backtick fence inside a fenced Markdown example closes it early and scrambles the rest; use four backticks for the outer fence. skillcheck does not catch this, so render the file (`gh api markdown`).

## Rules here

- Skill bodies stay agent-agnostic: no agent-specific tool names, slash commands or config paths.
- New skills match the format in CONTRIBUTING.md, including the closing Anti-Patterns table, and go through an issue first.
- Adding or renaming a skill updates the README table and the CHANGELOG in the same commit.
