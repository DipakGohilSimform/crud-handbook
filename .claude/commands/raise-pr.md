---
description: Raise a PR for the current branch following the repo's PR guidelines
---

# 🎯 OBJECTIVE

Take the current branch's finished work and open a PR that follows this repo's PR guidelines exactly — do not ask the user to redo formatting after the fact.

**Base branch is always `develop`.** All PRs target `develop` unless the user explicitly overrides.

# ✅ STEPS

## 1. Sanity check before anything else

- Run `git status` and `git diff` (staged + unstaged) against the base branch (`develop`) to see the full scope of change.
- Run `pnpm type-check` — do not proceed to commit if it fails; fix or surface the errors first.
- Compute the diff size (`git diff --stat <base>...HEAD`). If the changed lines exceed ~600 (excluding JSON fixtures / generated docs / lockfiles), stop and tell the user which logical pieces could split into separate PRs instead of opening one oversized PR.

## 2. Ticket number

- Look for a ticket reference (branch name, prior conversation, linked Jira/Zoho card). If none is available, ask the user for it — do not invent one.

## 3. Commit

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `<type>: concise summary` (single line is fine).
- Do **not** add `Co-Authored-By: Claude` or any AI attribution trailer to the commit message.
- Prefer one clean commit (or a few logically separated ones) over many "wip" commits — squash/reword before pushing if the history is messy.

## 4. Push

- `git push -u origin <branch-name>`.

## 5. PR title

Format: `<type>(<ticket-no>): concise title` — e.g. `feat(ENT-482): add document templates upload`. Type prefix matches the change: `feat`, `fix`, `chore`, `refactor`, etc.

## 6. PR body — fill in `.claude/docs/pull-request-template.md` exactly

```markdown
## Description

<1-3 sentences: what changed and why>

### Screenshots / Screencasts

<attach if the change is visual; omit the section content (keep heading) if not applicable>

### How to test

<numbered steps a reviewer can follow to verify the change>

## Related ticket

<link or ID>
```

Keep the Description short — this is a summary, not a changelog. Do not restate the diff line-by-line.

Note: this template lives under `.claude/docs/` (not `.github/`), so GitHub will not auto-fill it in the web UI — read the file, fill it in, and pass the result as the `--body` when opening the PR via `gh pr create` or the GitHub MCP tools.

## 7. Open the PR

- Use the GitHub MCP tools (or `gh pr create` if the GitHub CLI is available in the environment) targeting base branch `develop`.
- If this branch is a follow-up to an earlier unmerged PR on the same card (task was split because it was too large), base this PR on that PR's branch instead of `develop`, and mention the dependency in the description.

## 8. After opening

- If the user asks you to watch/babysit the PR, subscribe to its activity and resolve review-comment threads once addressed. If a suggestion is intentionally skipped, leave a reply explaining why instead of silently resolving it.

# ❌ NEVER DO

- ❌ Open a PR without running `pnpm type-check` first
- ❌ Add `Co-Authored-By: Claude` or similar AI attribution to commits
- ❌ Invent a ticket number
- ❌ Write a long, exhaustive PR description — keep it short, let the diff speak
- ❌ Silently split or silently balloon a PR past ~600 lines without flagging it to the user first
- ❌ Create a `.github/pull_request_template.md` — this repo's template lives under `.claude/docs/`

# END OF PROMPT
