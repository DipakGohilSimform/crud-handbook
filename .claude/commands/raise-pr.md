---
description: Raise a PR for the current branch following the repo's PR guidelines
---

# 🎯 OBJECTIVE

Take the current branch's finished work and open a clean, review-ready PR that follows this repo's guidelines exactly — run all checks, catch problems before they reach the reviewer, and never ask the user to redo formatting after the fact.

**Base branch is always `develop`.** All PRs target `develop` unless the user explicitly overrides.

Work top to bottom. If any **STOP** condition triggers, halt and surface it to the user — do not push or open a PR until it's resolved.

# ✅ STEPS

## 0. Preflight — where am I, is it safe to proceed

- `git rev-parse --abbrev-ref HEAD` — get the current branch.
  - **STOP** if `HEAD` (detached) — no branch to open a PR from.
  - **STOP** if the branch **is** the base branch (`develop`) or `main`/`master` — never open a PR from a shared branch. Tell the user to create a feature branch first.
- `git remote get-url origin` — confirm a remote exists. **STOP** if none.
- `git ls-remote --heads origin develop` — confirm the base branch exists on the remote **and note its exact case** (e.g. `develop` vs `Develop`; GitHub branch names are case-sensitive). Use the exact remote name everywhere downstream. **STOP** if the base branch does not exist.

## 1. Sanity check — scope, freshness, quality

- `git fetch origin develop` first (so the base ref is current — skipping this causes `fatal: ambiguous argument 'develop...HEAD'` and stale diffs).
- `git status` and `git diff` (staged + unstaged) — see the full working-tree state.
  - **STOP** if there are uncommitted changes the user hasn't decided on — ask whether to include them, rather than pushing a half-committed state. (Untracked scratch files are fine to leave.)
- Confirm the branch has commits ahead of base: `git rev-list --count origin/develop..HEAD`. **STOP** if `0` — nothing to PR.
- **Behind-base check:** `git rev-list --count HEAD..origin/develop`. If `> 0`, the branch is behind `develop` — warn the user and offer to rebase/merge before opening, so conflicts surface now, not at merge time.
- **Diff size:** `git diff --stat origin/develop...HEAD`. If changed lines exceed ~600 (excluding lockfiles / generated files / JSON fixtures), STOP and propose logical splits into separate PRs instead of one oversized PR. Never silently balloon past ~600.

### Project checks (auto-detect — do not assume pnpm)

- Detect the toolchain, then run only the checks that exist:
  - If `package.json` exists, read its `scripts`. Pick the package manager by lockfile: `pnpm-lock.yaml` → `pnpm`, `yarn.lock` → `yarn`, `package-lock.json` → `npm`, `bun.lockb` → `bun`.
  - Run, in order, only the scripts that are actually defined: `type-check` (or `typecheck` / `tsc`), `lint`, `test`, `build`.
  - **STOP** on the first failure — fix or surface the errors before committing; do not proceed with a red check.
- If there is **no `package.json`** (e.g. a plain HTML/static repo), there is nothing to type-check or build — **log that the checks were skipped and why**, then continue. Do not fabricate a passing check.

## 2. Secrets & large-file scan (before anything leaves the machine)

- Scan the diff for obvious secrets: `git diff origin/develop...HEAD | grep -nEi '(api[_-]?key|secret|password|token|BEGIN [A-Z ]*PRIVATE KEY|AKIA[0-9A-Z]{16})'`. **STOP** and warn if anything matches — never push a credential.
- Flag large files: any added file > 5 MB, or binaries that look accidental (`.env`, `.pem`, `.p12`, `dist/` build output that should be gitignored). Ask before including them.

## 3. Ticket number

- Look for a ticket reference (branch name, prior conversation, linked Jira/Zoho card). If none is available, ask the user for it — **do not invent one**. If the repo genuinely has no ticket system, use the no-ticket title format in step 5.

## 4. Commit

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `<type>: concise summary` (single line is fine). Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `perf`, `build`, `ci`.
- Do **not** add `Co-Authored-By: Claude` or any AI-attribution trailer.
- Prefer one clean commit (or a few logically separated ones) over many "wip" commits — reword/squash before pushing if history is messy.

## 5. PR title

- With a ticket: `<type>(<ticket-no>): concise title` — e.g. `feat(ENT-482): add document templates upload`.
- Without a ticket system: `<type>: concise title` — e.g. `chore: add raise-pr slash command`.
- Type prefix matches the dominant change in the diff.

## 6. Check for an existing PR from this branch

- `gh pr list --head <branch> --state open` (or `--state all` to see closed ones too).
  - If an **open** PR already exists for this branch → do **not** open a duplicate. Push the new commits (step 7) and tell the user the existing PR is updated. Report its URL.
  - If only **closed** PRs exist, it's fine to open a new one.

## 7. Push

- `git push -u origin <branch-name>`.
- If the remote rejects due to divergence (someone force-pushed / rebased), STOP and surface it — do not blindly `--force`.

## 8. PR body

Fill this template and pass it as `--body-file` (write to a temp file — avoids shell-quoting bugs with multi-line bodies):

```markdown
## Description

<1-3 sentences: what changed and why>

### Screenshots / Screencasts

<attach if the change is visual; keep the heading and write "N/A" if not applicable>

### How to test

<numbered steps a reviewer can follow to verify the change>

## Related ticket

<link or ID, or "N/A">
```

Keep the Description short — a summary, not a changelog. Do not restate the diff line-by-line.

## 9. Open the PR

- Use `gh pr create --base develop --head <branch> --title "<title>" --body-file <file>` (or the GitHub MCP tools) targeting the **exact-case** base branch from step 0.
  - **STOP** if `gh` is not installed or not authenticated (`gh auth status`) — tell the user to run `gh auth login` (interactive; cannot be done headless), then resume. Do not attempt to pass tokens around.
- **Draft:** if the work isn't ready for review, add `--draft` (or ask the user).
- **Reviewers / labels:** if the user names reviewers or labels, add `--reviewer <user>` / `--label <label>`. Otherwise skip — don't guess.
- **Stacked PR:** if this branch is a follow-up to an earlier unmerged PR on the same card (task split because it was too large), base this PR on that PR's branch instead of `develop`, and mention the dependency in the Description.
- Report the resulting PR URL to the user.

## 10. After opening

- If the user asks you to watch/babysit the PR, subscribe to its activity and resolve review-comment threads once addressed. If a suggestion is intentionally skipped, leave a reply explaining why instead of silently resolving it.

# ❌ NEVER DO

- ❌ Open a PR from `develop`, `main`, or `master` — always from a feature branch
- ❌ Skip the project checks silently — run what exists, and log what was skipped and why
- ❌ Push a diff containing secrets, credentials, or accidental large/binary files
- ❌ Diff against a stale base — always `git fetch origin develop` first
- ❌ Open a duplicate PR when an open one already exists for the branch
- ❌ Add `Co-Authored-By: Claude` or similar AI attribution to commits
- ❌ Invent a ticket number
- ❌ Write a long, exhaustive PR description — keep it short, let the diff speak
- ❌ Silently split or silently balloon a PR past ~600 lines without flagging it first
- ❌ `git push --force` to recover from divergence without user confirmation

# END OF PROMPT
