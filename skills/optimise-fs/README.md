# optimise-fs

**A cleanup for your agent's workspace, so the next session is cheaper, sharper and less likely to make things up.**

Say **"optimise the workspace"** (or run `/optimise-fs`) and the agent will:

- shrink what loads into every session: the memory index, `CLAUDE.md` / `AGENTS.md`, plans
- merge duplicate memories, drop superseded ones, and keep every rule with its reason
- rewrite docs that drifted from what's true now, fix dead links and paths, and give project docs one shape
- list leftover clutter for you to approve: temp files, build output, caches, old agent sessions, unused container images
- offer to fold, retire, archive or delete dormant repos, after checking what still depends on them, with a backup first
- check that services still run, and report what shrank and what needs your call

It deletes, stops, commits, pushes and deploys nothing without your OK. Text it edits is undoable through git or a backup it makes first.

## Install

```
npx skills add dave8172/skills --skill optimise-fs
```

Claude Code plugin: `/plugin install optimise-fs --marketplace dave8172/skills`.

Needs nothing else. Repo steps use `git`, and GitHub steps use the `gh` CLI. Works in any agent that reads `SKILL.md` files.

This skill was called `dream` until December 2026.

MIT licensed. Made by [@dave8172](https://x.com/dave8172).
