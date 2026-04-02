---
name: push
description: Stage, commit, and push changes. Opens MR creation link on first branch commit.
disable-model-invocation: true
allowed-tools: Bash(git *), Bash(open *)
---

Follow these steps precisely. Do NOT skip any step.

## Step 1 — Identify the working directory context

Run these commands in parallel:
- `git rev-parse --show-toplevel` — to identify the repo root
- `git rev-parse --abbrev-ref HEAD` — to get the current branch name
- `git worktree list` — to check if this is a worktree

Report the repo root, branch, and whether this is a worktree.

## Step 2 — Review changes

Run these commands in parallel:
- `git status -s` — short status of all changed/untracked files
- `git diff --stat` — summary of unstaged changes
- `git diff --cached --stat` — summary of staged changes

If there are NO changes at all (nothing staged, modified, or untracked), stop and tell the user there is nothing to push.

## Step 3 — Check commit history for naming convention

Run: `git log --oneline -15`

Analyze the recent commit messages and identify the naming convention (e.g., conventional commits like `feat:`, `fix:`, prefixed with ticket IDs, imperative mood, lowercase, etc.).

## Step 4 — Stage and commit

1. Stage all relevant changed files. Prefer `git add -A` unless there are files that obviously should not be committed (secrets, `.env`, large binaries). If you spot such files, warn the user and exclude them.
2. Draft a short, meaningful commit message that:
   - Follows the naming convention identified in Step 3
   - Summarizes the **why** of the change, not just the **what**
   - Has a concise title line (no strict character limit — clarity wins over brevity)
   - Has a description body after a blank line explaining the reasoning behind the change
3. Create the commit. Use a HEREDOC to pass the message:
   ```
   git commit -m "$(cat <<'EOF'
   your message here
   EOF
   )"
   ```

## Step 5 — Detect rebase

Check if the branch has diverged from its remote tracking branch:

```
git rev-list --left-right --count HEAD...@{upstream} 2>/dev/null
```

If both sides are non-zero, the branch was rebased and a force push is needed.

## Step 6 — Push

If the branch was rebased (detected in Step 5), use:
```
git push --force-with-lease --set-upstream origin HEAD
```

Otherwise, use a normal push:
```
git push --set-upstream origin HEAD
```

If the push fails, diagnose and report the error.

## Step 7 — Open MR link (first commit on branch only)

Determine if this is the first commit on the branch by checking if the remote tracking branch existed before the push. Use:

```
git log origin/main..HEAD --oneline 2>/dev/null || git log origin/master..HEAD --oneline 2>/dev/null
```

If there is exactly **one** commit in that range (the one just created), this is the first commit on the branch. Detect the remote URL and open the merge/pull request creation page:

- **GitLab**: `open "https://<host>/<org>/<repo>/-/merge_requests/new?merge_request[source_branch]=<branch>"`
- **GitHub**: `open "https://<host>/<org>/<repo>/compare/<branch>?expand=1"`

Parse the remote URL from `git remote get-url origin` to determine host, org, repo, and whether it's GitHub or GitLab. Handle both SSH (`git@host:org/repo.git`) and HTTPS URL formats. Strip `.git` suffix if present.
