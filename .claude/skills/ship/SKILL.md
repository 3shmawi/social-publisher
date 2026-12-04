---
name: ship
description: Ship a finished change end to end without asking — commit, push, open the PR, wait for every CI check, fix what fails and push again, then squash-merge it once everything is green. Use whenever a feature, fix or chore in this repo is done, or the user says "ship it", "open a PR", "merge when green", "auto-merge".
---

# Ship: PR → green → merge (no asking)

A finished change is not done until it is merged. Run this whole cycle on
your own: the owner has asked for it to be automatic, so do **not** stop to
ask before opening, fixing or merging. Stop only for the cases in
"When to stop" below.

Set these once (cloud sessions: only `gh api` works, so every step uses it):

```bash
REPO=$(git remote get-url origin | sed -E 's#(git@|https://)[^/:]+[/:]##; s#\.git$##; s#^git/##')
BRANCH=$(git branch --show-current)
```

## 1. Before the PR

1. Run this repo's local checks from `CLAUDE.md` (tests, analyze/typecheck,
   format). Fix them first: CI is slower than your shell.
2. Commit (Conventional Commits + attribution) and push to your branch
   (`git push -u origin "$BRANCH"`).

## 2. Open the PR

Reuse an open PR for the branch if there is one:

```bash
gh api "repos/$REPO/pulls?head=${REPO%%/*}:$BRANCH&state=open" --jq '.[0].number'
```

Otherwise create it. The title is the squash commit, so it must be a valid
Conventional Commit (`feat: …`, `fix: …`); fill in the repo's PR template
if it has one:

```bash
gh api -X POST "repos/$REPO/pulls" -f base=main -f head="$BRANCH" \
  -f title="feat: …" -f body="…" -F draft=true --jq .number
```

Then start watching it:
- **Cloud session**: call `subscribe_pr_activity` for the PR and end your
  turn. CI results and comments arrive as events and wake you, so don't
  poll or `sleep`.
- **Local CLI**: `gh pr checks <n> --watch --interval 60` (blocks until done).

## 3. Read the result (on every CI event)

Only the PR's **current head commit** counts:

```bash
SHA=$(gh api "repos/$REPO/pulls/$N" --jq .head.sha)
gh api "repos/$REPO/commits/$SHA/check-runs?per_page=100" \
  --jq '.check_runs[] | [.name, .status, (.conclusion // "-"), .id] | @tsv'
gh api "repos/$REPO/commits/$SHA/status" --jq '.state, (.statuses[] | [.context, .state] | @tsv)'
```

- **Some check still queued / in progress** → end the turn; wait for the next event.
- **Any `failure`, `timed_out`, `cancelled`, `action_required`**, or a
  commit status that is `failure` / `error` → go to 4.
- **Green**: at least one check run, every one `completed` with `success`,
  `skipped` or `neutral`, and the commit status not `failure`, `error` or
  `pending` (`pending` with no statuses at all is fine) → go to 5.

## 4. Fix a failure, then push again

1. Read the failing job's log, not the whole run:
   ```bash
   gh api "repos/$REPO/check-runs/<id>" --jq '.output.title, .output.summary, .details_url'
   gh api "repos/$REPO/actions/jobs/<job_id>/logs" | grep -n -i -B5 -A20 'error\|fail' | tail -n 120
   ```
   (`<job_id>` is the number after `/job/` in `details_url`.)
2. **Infrastructure, not code** (runner lost, network / 5xx / rate limit,
   package mirror 404, a timeout in a step you didn't touch): re-run the
   failed jobs once, `gh api -X POST repos/$REPO/actions/runs/<run_id>/rerun-failed-jobs`,
   and go back to 3.
3. **Real failure**: find the root cause, fix it in code, reproduce and
   confirm locally with the same command CI ran, commit
   (`fix: …` / `test: …` / `ci: …`), push. The push restarts CI → back to 3.
4. **Conflicts with `main`** (`mergeable` is `false`): `git fetch origin main
   && git merge origin/main`, resolve, run the checks, push → back to 3.

Never get to green by cheating: don't skip, delete, weaken or quarantine a
test, don't lower a coverage or lint threshold, don't add
`continue-on-error`, don't update a golden you haven't looked at, and
don't change CI to stop running a check. Fix the cause.

## 5. Merge

1. If the PR is a draft, mark it ready:
   cloud `gh api -X POST repos/$REPO/pulls/$N/ccr/ready_for_review`;
   local `gh pr ready $N`.
2. Squash-merge **exactly the commit that went green**. Passing `sha` makes
   GitHub refuse if anything was pushed since:
   ```bash
   gh api -X PUT "repos/$REPO/pulls/$N/merge" -f merge_method=squash -f sha="$SHA" --jq .message
   ```
3. If GitHub refuses:
   - *Base branch was modified / branch is out of date* (required checks
     with "up to date" on) → `gh api -X PUT repos/$REPO/pulls/$N/update-branch`,
     then wait for the new checks (back to 3).
   - *Head branch was modified* → someone pushed; back to 3 with the new head.
   - Merging isn't permitted for this token → enable GitHub auto-merge instead
     (cloud: `gh api -X PUT repos/$REPO/pulls/$N/ccr/auto_merge -f merge_method=squash`;
     local: `gh pr merge $N --auto --squash`). GitHub then merges when the
     required checks pass.
4. Confirm with `gh api repos/$REPO/pulls/$N --jq '.merged, .merge_commit_sha'`,
   unsubscribe from the PR (cloud), and tell the user in one or two lines:
   PR link, what merged, and what you fixed on the way.

## When to stop (and only then)

Leave the PR open, keep it a draft, and tell the user what's blocking it if:
- the same check still fails after **3 fix attempts**, or a failure needs
  a decision only the owner can make (a secret, a store / billing setting,
  a design choice, a breaking change to a public API);
- a reviewer requested changes, or a comment asks you to hold off;
- the PR isn't yours (opened by someone else or another tool: Dependabot
  and the weekly bot PRs have their own auto-merge);
- the fix needs `--admin`, a force-push to `main`, or a test change of the
  kind banned in 4.

After merging, the next change starts from a fresh branch off the new `main`.
