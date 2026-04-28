# Skill Self-Consistency Phase 1 Implementation Plan

> **For agentic workers:** Use `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the current curated skill set self-consistent by removing hard references to missing skills/files and by making the completion path work in this local repo.

**Architecture:** Keep the existing skill set and file layout. Prefer the smallest possible documentation edits: remove or soften dead dependencies, keep `finishing-a-development-branch` as the completion handoff, and validate the result with targeted text searches plus a manual read-through of the edited skills.

**Tech Stack:** Markdown skill docs, git, ripgrep (`rg`)

---

## Assumptions

- Phase 1 is about **self-consistency**, not full redesign.
- We are optimizing for the current repo contents, not full upstream Superpowers compatibility.
- We will **keep** `finishing-a-development-branch`, but make it standalone.
- We will **not** restore deleted heavy workflow pieces such as `using-git-worktrees` or `subagent-driven-development` in this phase.

### Task 1: Baseline dependency inventory

**Files:**
- Modify: none
- Inspect: `brainstorming/SKILL.md`
- Inspect: `executing-plans/SKILL.md`
- Inspect: `finishing-a-development-branch/SKILL.md`
- Inspect: `writing-plans/SKILL.md`

- [ ] **Step 1: Capture the current hard references before editing**

Run:
```bash
rg -n "superpowers:|visual-companion|using-git-worktrees|subagent-driven-development|finishing-a-development-branch" brainstorming/SKILL.md executing-plans/SKILL.md finishing-a-development-branch/SKILL.md writing-plans/SKILL.md
```

Expected: hits showing the current broken or outdated references so later validation can prove they were removed or softened.

- [ ] **Step 2: Confirm the current repo context that affects completion behavior**

Run:
```bash
git branch --show-current && echo '---' && git remote -v || true && echo '---' && git worktree list || true
```

Expected: evidence for whether branch/remote/worktree assumptions in `finishing-a-development-branch` are valid in this repo.

- [ ] **Step 3: Commit the baseline notes after the first editable task lands**

```bash
# No commit in this task. Baseline only.
```

### Task 2: Remove the broken Visual Companion path from brainstorming

**Files:**
- Modify: `brainstorming/SKILL.md`
- Validate: `brainstorming/SKILL.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "skills/brainstorming/visual-companion.md|Offer visual companion|## Visual Companion" brainstorming/SKILL.md
```

Expected: FAIL for self-consistency — the file currently contains a dead path and a Visual Companion workflow we are not carrying in Phase 1.

- [ ] **Step 2: Replace the checklist and process flow so brainstorming stays text-only**

Replace this checklist block:
```markdown
1. **Explore project context** — check files, docs, recent commits
2. **Offer visual companion** (if topic will involve visual questions) — this is its own message, not combined with a clarifying question. See the Visual Companion section below.
3. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
4. **Propose 2-3 approaches** — with trade-offs and your recommendation
5. **Present design** — in sections scaled to their complexity, get user approval after each section
6. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
7. **Spec self-review** — quick inline check for placeholders, contradictions, ambiguity, scope (see below)
8. **User reviews written spec** — ask user to review the spec file before proceeding
9. **Transition to implementation** — invoke writing-plans skill to create implementation plan
```

with:
```markdown
1. **Explore project context** — check files, docs, recent commits
2. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
3. **Propose 2-3 approaches** — with trade-offs and your recommendation
4. **Present design** — in sections scaled to their complexity, get user approval after each section
5. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
6. **Spec self-review** — quick inline check for placeholders, contradictions, ambiguity, scope (see below)
7. **User reviews written spec** — ask user to review the spec file before proceeding
8. **Transition to implementation** — invoke writing-plans skill to create implementation plan
```

Replace this process-flow block:
```markdown
    "Visual questions ahead?" [shape=diamond];
    "Offer Visual Companion\n(own message, no other content)" [shape=box];
    "Ask clarifying questions" [shape=box];
```

and the related edges:
```markdown
    "Explore project context" -> "Visual questions ahead?";
    "Visual questions ahead?" -> "Offer Visual Companion\n(own message, no other content)" [label="yes"];
    "Visual questions ahead?" -> "Ask clarifying questions" [label="no"];
    "Offer Visual Companion\n(own message, no other content)" -> "Ask clarifying questions";
```

with the simpler text-only flow:
```markdown
    "Ask clarifying questions" [shape=box];
```

and:
```markdown
    "Explore project context" -> "Ask clarifying questions";
```

- [ ] **Step 3: Delete the entire `## Visual Companion` section at the end of the file**

Delete from:
```markdown
## Visual Companion
```

through the final line:
```markdown
`skills/brainstorming/visual-companion.md`
```

Do not replace it.

- [ ] **Step 4: Run validation to verify the dead Visual Companion path is gone**

Run:
```bash
rg -n "skills/brainstorming/visual-companion.md|Offer visual companion|## Visual Companion" brainstorming/SKILL.md
```

Expected: no matches.

- [ ] **Step 5: Commit**

```bash
git add brainstorming/SKILL.md
git commit -m "fix: remove broken visual companion path from brainstorming"
```

### Task 3: Make executing-plans depend only on skills that still exist

**Files:**
- Modify: `executing-plans/SKILL.md`
- Validate: `executing-plans/SKILL.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "using-git-worktrees|subagent-driven-development|TodoWrite|finishing-a-development-branch" executing-plans/SKILL.md
```

Expected: matches showing outdated assumptions. `finishing-a-development-branch` should remain; the others should be removed or softened.

- [ ] **Step 2: Update the overview and review step to be platform-neutral**

Replace:
```markdown
**Note:** Tell your human partner that Superpowers works much better with access to subagents. The quality of its work will be significantly higher if run on a platform with subagent support (such as Claude Code or Codex). If subagents are available, use superpowers:subagent-driven-development instead of this skill.
```

with:
```markdown
**Note:** This repo's Phase 1 workflow runs inline in a single session. Do not require subagents to use this skill.
```

Replace:
```markdown
4. If no concerns: Create TodoWrite and proceed
```

with:
```markdown
4. If no concerns: Create a task checklist using your platform's task-tracking tool if available; otherwise track progress inline and proceed
```

- [ ] **Step 3: Keep the completion handoff, but remove the missing workflow dependency**

Keep this block unchanged:
```markdown
After all tasks complete and verified:
- Announce: "I'm using the finishing-a-development-branch skill to complete this work."
- **REQUIRED SUB-SKILL:** Use superpowers:finishing-a-development-branch
- Follow that skill to verify tests, present options, execute choice
```

Replace the Integration section:
```markdown
## Integration

**Required workflow skills:**
- **superpowers:using-git-worktrees** - REQUIRED: Set up isolated workspace before starting
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:finishing-a-development-branch** - Complete development after all tasks
```

with:
```markdown
## Integration

**Related workflow skills:**
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:finishing-a-development-branch** - Completes development after all tasks
```

- [ ] **Step 4: Run validation to confirm the missing dependencies are gone**

Run:
```bash
rg -n "using-git-worktrees|subagent-driven-development|TodoWrite" executing-plans/SKILL.md
```

Expected: no matches.

Run:
```bash
rg -n "finishing-a-development-branch" executing-plans/SKILL.md
```

Expected: matches remain in the completion step and integration section.

- [ ] **Step 5: Commit**

```bash
git add executing-plans/SKILL.md
git commit -m "fix: make executing-plans self-contained"
```

### Task 4: Make finishing-a-development-branch safe in this repo

**Files:**
- Modify: `finishing-a-development-branch/SKILL.md`
- Validate: `finishing-a-development-branch/SKILL.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "using-git-worktrees|subagent-driven-development|Options 1 & 4|Options 1, 2, 4|git pull|git push -u origin|gh pr create|git worktree remove" finishing-a-development-branch/SKILL.md
```

Expected: matches showing missing-skill references, contradictory cleanup guidance, and unconditional branch/remote/worktree assumptions.

- [ ] **Step 2: Replace the base-branch and option text with a local-safe version**

Replace Step 2:
````markdown
### Step 2: Determine Base Branch

```bash
# Try common base branches
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

Or ask: "This branch split from main - is that correct?"
````

with:
````markdown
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
````

Replace the option prompt:
```markdown
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

with:
```markdown
Implementation complete. What would you like to do?

1. Keep the current branch as-is
2. Push this branch and create a Pull Request (only if a remote is configured)
3. Merge this branch locally into another branch (only if you are on a separate feature branch)
4. Discard this work

Which option?
```

- [ ] **Step 3: Replace the execution steps so each option is conditional and non-contradictory**

Replace the existing `### Step 4: Execute Choice` and `### Step 5: Cleanup Worktree` sections with:
````markdown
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
````

- [ ] **Step 4: Remove dead integration references and fix the contradictory quick reference**

Replace:
```markdown
| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | ✓ | - | - | ✓ |
| 2. Create PR | - | ✓ | ✓ | - |
| 3. Keep as-is | - | - | ✓ | - |
| 4. Discard | - | - | - | ✓ (force) |
```

with:
```markdown
| Option | Keep current checkout | Push/PR | Local merge | Destructive cleanup |
|--------|------------------------|---------|-------------|---------------------|
| 1. Keep current branch | ✓ | - | - | - |
| 2. Push and create PR | ✓ | ✓ | - | - |
| 3. Merge locally | depends on branch setup | - | ✓ | optional after merge |
| 4. Discard | - | - | - | only after explicit confirmation |
```

Replace the Integration section:
```markdown
## Integration

**Called by:**
- **subagent-driven-development** (Step 7) - After all tasks complete
- **executing-plans** (Step 5) - After all batches complete

**Pairs with:**
- **using-git-worktrees** - Cleans up worktree created by that skill
```

with:
```markdown
## Integration

**Called by:**
- **executing-plans** - After all planned work and verification complete

**Notes:**
- This skill must adapt to the current repo state instead of assuming a worktree, remote, or feature branch exists.
- Use `verification-before-completion` principles before making success claims about merges, pushes, or cleanup.
```

- [ ] **Step 5: Run validation to confirm the dead references and contradictions are gone**

Run:
```bash
rg -n "using-git-worktrees|subagent-driven-development|Options 1 & 4|Options 1, 2, 4" finishing-a-development-branch/SKILL.md
```

Expected: no matches.

Run:
```bash
rg -n "executing-plans|verification-before-completion|git remote -v|git worktree list" finishing-a-development-branch/SKILL.md
```

Expected: matches present.

- [ ] **Step 6: Commit**

```bash
git add finishing-a-development-branch/SKILL.md
git commit -m "fix: make branch-finishing workflow repo-safe"
```

### Task 5: Remove missing subagent references from writing-plans

**Files:**
- Modify: `writing-plans/SKILL.md`
- Validate: `writing-plans/SKILL.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "subagent-driven-development|dedicated worktree|Subagent-Driven" writing-plans/SKILL.md
```

Expected: matches showing references to a workflow skill that is not present in this curated set.

- [ ] **Step 2: Make the plan header and context match the current repo workflow**

Replace:
```markdown
**Context:** This should be run in a dedicated worktree (created by brainstorming skill).
```

with:
```markdown
**Context:** Prefer an isolated branch or worktree when available, but do not block planning on workflow setup that is outside this repo.
```

Replace the plan header template line:
```markdown
> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
```

with:
```markdown
> **For agentic workers:** Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
```

- [ ] **Step 3: Simplify the execution handoff to the skill set that still exists**

Replace this block:
```markdown
**"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?"**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- Fresh subagent per task + two-stage review

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Batch execution with checkpoints for review
```

with:
```markdown
**"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Next step:**

**Inline Execution** - Execute tasks in this session using executing-plans, with review checkpoints as needed

**Start execution?"**

**If yes:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Execute the plan task-by-task with verification at each step
```

- [ ] **Step 4: Run validation to confirm the missing subagent references are gone**

Run:
```bash
rg -n "subagent-driven-development|Subagent-Driven" writing-plans/SKILL.md
```

Expected: no matches.

Run:
```bash
rg -n "superpowers:executing-plans" writing-plans/SKILL.md
```

Expected: matches remain.

- [ ] **Step 5: Commit**

```bash
git add writing-plans/SKILL.md
git commit -m "fix: align writing-plans with inline execution workflow"
```

### Task 6: Final self-consistency verification sweep

**Files:**
- Validate: `brainstorming/SKILL.md`
- Validate: `executing-plans/SKILL.md`
- Validate: `finishing-a-development-branch/SKILL.md`
- Validate: `writing-plans/SKILL.md`

- [ ] **Step 1: Run the targeted missing-reference sweep**

Run:
```bash
rg -n "superpowers:(using-git-worktrees|subagent-driven-development)" brainstorming/SKILL.md executing-plans/SKILL.md finishing-a-development-branch/SKILL.md writing-plans/SKILL.md
```

Expected: no matches.

Run:
```bash
rg -n "skills/brainstorming/visual-companion.md|## Visual Companion|Offer visual companion" brainstorming/SKILL.md
```

Expected: no matches.

- [ ] **Step 2: Run the positive-reference sweep to ensure the remaining workflow chain still exists**

Run:
```bash
rg -n "superpowers:writing-plans|superpowers:executing-plans|superpowers:finishing-a-development-branch|verification-before-completion" brainstorming/SKILL.md executing-plans/SKILL.md finishing-a-development-branch/SKILL.md writing-plans/SKILL.md
```

Expected: matches confirming the reduced workflow chain still connects.

- [ ] **Step 3: Manually read the edited files end-to-end**

Read these files fully and check for:
```text
- contradictions introduced by the edits
- references to missing files or tools
- instructions that still assume a branch/worktree/remote must exist
- accidental scope creep beyond Phase 1 self-consistency
```

- [ ] **Step 4: Commit the final pass**

```bash
git add brainstorming/SKILL.md executing-plans/SKILL.md finishing-a-development-branch/SKILL.md writing-plans/SKILL.md
git commit -m "chore: complete phase 1 skill self-consistency sweep"
```
