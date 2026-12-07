# AGENTS.md

## Agent skills

### Issue tracker

Issues live in GitHub Issues for `payouri/youripailloux.com`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), plus `epic` for parent issues. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Work in your own worktree

A checkout has one `.astro/` folder, and every `astro dev`, `astro build` and Playwright run rewrites it (`content-modules.mjs`, `data-store.json`). Two of them in the same checkout break each other. On 2026-12-07 a build from one session emptied the content map of another session's dev server, and every proof page returned `UnknownContentCollectionError` until the server restarted.

Before you build, test or start a dev server, create a worktree of your own next to the repo, never inside it (the dev server would watch it):

```bash
git worktree add ../youripailloux.com.worktrees/<branch> -b <branch>   # drop -b for an existing branch
cd ../youripailloux.com.worktrees/<branch> && pnpm install
```

- Leave the main checkout at `~/devops/youripailloux.com` to Youri. Don't build, test or run a dev server there.
- A new worktree starts from the branch's last commit. Uncommitted changes in another checkout are not in it.
- Start your dev server on a port other than 4321: `pnpm exec astro dev --port <free port>`.
- Playwright always serves on port 4399, so run one test suite at a time across all worktrees.
- Once your work has landed, remove the worktree: `git worktree remove ../youripailloux.com.worktrees/<branch>`.
