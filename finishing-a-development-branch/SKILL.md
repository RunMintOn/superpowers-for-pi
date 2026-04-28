---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured options for merge, PR, or cleanup
---

# Finishing a Development Branch

## Overview

Guide completion of development work by presenting clear options and handling chosen workflow.

**Core principle:** Verify tests → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

## The Process

### Step 1: Verify Tests

**Before presenting options, verify tests pass:**

```bash
# Run project's test suite
npm test / cargo test / pytest / go test ./...
```

**If tests fail:**
```
Tests failing (<N> failures). Must fix before completing:

[Show failures]

Cannot proceed with merge/PR until tests pass.
```

Stop. Don't proceed to Step 2.

**If tests pass:** Continue to Step 2.

### Step 2: Determine Current Branch Context

Run:
```bash
git branch --show-current && echo '---' && git remote -v || true && echo '---' && git worktree list || true
```

Use this to determine:
- the current branch name
- whether a remote is configured
- whether the checkout is a linked worktree

If the repo is on `main`/`master` with no feature branch, do not offer branch-merge or branch-delete actions that assume a separate feature branch exists.

### Step 3: Present Options

Present exactly these 4 options:

```
Implementation complete. What would you like to do?

1. Keep the current branch as-is
2. Push this branch and create a Pull Request (only if a remote is configured)
3. Merge this branch locally into another branch (only if you are on a separate feature branch)
4. Discard this work

Which option?
```

### Step 4: Execute Choice

#### Option 1: Keep Current Branch

Report the current branch name and leave the checkout untouched.

#### Option 2: Push and Create PR

First confirm a remote exists:
```bash
git remote -v
```

If no remote exists, stop and tell the user push/PR is unavailable in this repo.

If a remote exists:
```bash
git push -u origin $(git branch --show-current)
gh pr create --title "<title>" --body "<body>"
```

Do not remove the checkout after this option.

#### Option 3: Merge Locally

First confirm you are on a separate feature branch:
```bash
git branch --show-current
```

If the current branch is `main` or `master`, stop and ask the user which target branch strategy they want instead of guessing.

If on a separate feature branch, ask which local branch to merge into, then run:
```bash
git checkout <target-branch>
git merge <feature-branch>
```

After the merge, re-run the relevant verification command before claiming success.

#### Option 4: Discard

**Confirm first:**
```text
This will permanently delete the current unmerged work from this branch.
Type 'discard' to confirm.
```

Wait for exact confirmation before destructive actions.

If confirmed and you are on a separate feature branch, delete it with the appropriate git command.
If confirmed and you are on `main`/`master`, do not guess; ask whether the user wants a hard reset, revert, or manual cleanup.

### Step 5: Cleanup Checkout

Only offer worktree cleanup if `git worktree list` shows the current checkout is a linked worktree.
Only offer branch deletion if the current branch is a separate feature branch.
Do not claim cleanup happened unless the command was actually run.

## Quick Reference

| Option | Keep current checkout | Push/PR | Local merge | Destructive cleanup |
|--------|------------------------|---------|-------------|---------------------|
| 1. Keep current branch | ✓ | - | - | - |
| 2. Push and create PR | ✓ | ✓ | - | - |
| 3. Merge locally | depends on branch setup | - | ✓ | optional after merge |
| 4. Discard | - | - | - | only after explicit confirmation |

## Common Mistakes

**Skipping test verification**
- **Problem:** Merge broken code, create failing PR
- **Fix:** Always verify tests before offering options

**Open-ended questions**
- **Problem:** "What should I do next?" → ambiguous
- **Fix:** Present exactly 4 structured options

**Automatic cleanup assumptions**
- **Problem:** Remove a checkout or branch without first confirming that a linked worktree or separate feature branch exists
- **Fix:** Inspect repo state first, then only offer cleanup actions that actually apply

**No confirmation for discard**
- **Problem:** Accidentally delete work
- **Fix:** Require typed "discard" confirmation

## Red Flags

**Never:**
- Proceed with failing tests
- Merge without verifying tests on result
- Delete work without confirmation
- Force-push without explicit request

**Always:**
- Verify tests before offering options
- Present exactly 4 options
- Get typed confirmation for Option 4
- Inspect repo state before suggesting branch deletion or worktree cleanup

## Integration

**Called by:**
- **executing-plans** - After all planned work and verification complete

**Notes:**
- This skill must adapt to the current repo state instead of assuming a worktree, remote, or feature branch exists.
- Use `verification-before-completion` principles before making success claims about merges, pushes, or cleanup.
