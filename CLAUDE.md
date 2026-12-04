# social-publisher

Reusable GitHub Actions workflow that announces app releases on social
platforms (see `README.md` and `docs/`).

## Checks before a PR
```bash
npm ci && npm run check                              # typecheck + vitest
pipx run zizmor==1.31.1 --min-severity low .github   # workflow security
```

## Ship it yourself (`.claude/skills/ship/`)
A finished change is merged, not left as a PR. Without asking: push, open
the PR, wait for every CI check, fix what fails (root cause, never by
skipping or weakening a check) and push again, then squash-merge once all
checks on the head commit are green. Stop and report only after 3 failed
fix attempts on the same check, a decision only the owner can make, or a
reviewer asking for changes.

PR titles are Conventional Commits (they are the squash commit); each
`feat`/`fix` merge to `main` tags a new version (`release.yml`), which the kit's weekly
bump picks up.
