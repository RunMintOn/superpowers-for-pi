# Routing Depth Phase 2 Implementation Plan

> **For agentic workers:** Use `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the heavy `using-superpowers` entry skill with a lighter routing model, and make `brainstorming` support both lightweight (L1) and full (L2) workflow depth.

**Architecture:** Remove centralized routing from `using-superpowers` and move the depth model into stable repo guidance. Keep the downstream chain explicit: L1 can stop after lightweight brainstorming and execute directly; L2 continues from brainstorming into `writing-plans`, then `executing-plans`, then `finishing-a-development-branch`.

**Tech Stack:** Markdown skill docs, repo guidance docs, git, ripgrep (`rg`)

---

## Scope

Phase 2 is about workflow-depth routing, not broad skill redesign.

We will:
- remove `using-superpowers` as a required entry skill
- rewrite `路由参考.md` for Pi instead of Codex plan-only mode
- update `brainstorming/SKILL.md` so it supports both L1 and L2 depth
- preserve the existing downstream execution chain for L2

We will not:
- redesign TDD or verification rules
- merge skills together yet
- broaden this phase into a full UX rewrite of every skill

### Task 1: Baseline current routing and handoff points

**Files:**
- Inspect: `路由参考.md`
- Inspect: `using-superpowers/SKILL.md`
- Inspect: `brainstorming/SKILL.md`
- Inspect: `writing-plans/SKILL.md`
- Inspect: `executing-plans/SKILL.md`

- [ ] **Step 1: Capture the current routing references**

Run:
```bash
rg -n "using-superpowers|brainstorming|writing-plans|executing-plans|finishing-a-development-branch|plan-only mode|Level 0|Level 1|Level 2|L0|L1|L2" 路由参考.md using-superpowers/SKILL.md brainstorming/SKILL.md writing-plans/SKILL.md executing-plans/SKILL.md
```

Expected: hits showing the current centralized-entry model, Codex-specific wording, and fixed brainstorming → writing-plans handoff.

- [ ] **Step 2: Confirm `using-superpowers` is not required by any remaining skill**

Run:
```bash
rg -n "using-superpowers" .
```

Expected: either no behavioral dependency from other kept skills, or only references in docs/plans that can be updated safely.

### Task 2: Rewrite `路由参考.md` as the canonical depth model

**Files:**
- Modify: `路由参考.md`
- Validate: `路由参考.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "plan-only mode|Codex|EnterPlanMode" 路由参考.md
```

Expected: matches showing platform-specific wording that should be removed for Pi.

- [ ] **Step 2: Replace the current contents with a Pi-native 3-level routing guide**

Write this content to `路由参考.md`:

```markdown
# Workflow Depth Routing

This file defines how deeply the workflow should expand for a given task.
It does not decide whether a skill is relevant; it decides how much process is warranted once the task is understood.

Core rule:
- keep the workflow proportional to task complexity, risk, and rework cost
- do not skip rigid quality disciplines when they truly apply
- do not expand simple work into heavy spec/plan workflow without a concrete payoff

## Level 0 — Direct Handling

Use Level 0 when the task is very small, clear, and low risk.
Examples:
- a pure question
- a very local check
- a single obvious documentation fix
- a tiny, well-bounded change with little ambiguity

Behavior:
- do not enter heavy workflow
- do not write a formal spec or plan file
- make only the minimum necessary judgment before acting
- if code is changed, still apply relevant quality discipline such as TDD and verification-before-completion

## Level 1 — Lightweight Brainstorming

Use Level 1 when the task is still relatively small, but action should follow a short discussion first.
Examples:
- a small feature or behavior tweak
- a task with a few plausible approaches
- a task where success criteria or boundaries should be clarified before editing

Behavior:
- use brainstorming in lightweight mode
- clarify the goal, constraints, and preferred approach
- produce a short mini-plan in the conversation itself
- do not require a formal spec file
- do not require `writing-plans`
- after alignment, proceed directly to execution

## Level 2 — Full Workflow

Use Level 2 when the task is complex, high-risk, multi-step, or likely to cause rework if underspecified.
Examples:
- multi-file or multi-stage implementation
- unclear requirements or architecture
- work with significant breakage risk
- tasks that need explicit reviewable design and execution planning

Behavior:
- use full brainstorming
- write the spec
- hand off to `writing-plans`
- execute with `executing-plans`
- finish with `finishing-a-development-branch` when applicable

## Cross-Cutting Disciplines

These are not tied to only one level:
- use `test-driven-development` when changing implementation code and tests are appropriate
- use `verification-before-completion` before claiming work is complete, fixed, or passing

## Practical Rule

Default to the lightest workflow that still keeps total cost low.
If skipping structure would create confusion, risk, or rework, move up a level.
If the task is already clear and tiny, do not inflate it.
```

- [ ] **Step 3: Run validation to confirm Codex-specific routing terms are gone**

Run:
```bash
rg -n "plan-only mode|Codex|EnterPlanMode" 路由参考.md
```

Expected: no matches.

Run:
```bash
rg -n "Level 0|Level 1|Level 2|brainstorming|writing-plans|executing-plans|finishing-a-development-branch|test-driven-development|verification-before-completion" 路由参考.md
```

Expected: matches confirming the new depth model is present.

- [ ] **Step 4: Commit**

```bash
git add 路由参考.md
git commit -m "docs: define pi-native workflow depth routing"
```

### Task 3: Remove `using-superpowers` as a formal skill

**Files:**
- Modify: `using-superpowers/SKILL.md`
- Validate: `using-superpowers/SKILL.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "before ANY response|1% chance|Invoke Skill tool|Create TodoWrite|About to EnterPlanMode|Invoke brainstorming skill|Use when starting any conversation" using-superpowers/SKILL.md
```

Expected: matches showing the old centralized entry model.

- [ ] **Step 2: Replace the skill with a short deprecation note**

Replace the full contents of `using-superpowers/SKILL.md` with:

```markdown
---
name: using-superpowers
description: Deprecated. Routing now lives in repo guidance instead of a dedicated entry skill.
---

# using-superpowers

This skill is deprecated in this curated Pi workflow.

Routing guidance now lives in:
- `路由参考.md` for workflow-depth decisions
- `AGENTS.md` for repository-wide operating rules

Do not require a dedicated entry skill before every response.
Instead:
- determine the task's workflow depth using repo guidance
- use `brainstorming` in lightweight mode for Level 1 work
- use full `brainstorming -> writing-plans -> executing-plans` for Level 2 work
- apply `test-driven-development` and `verification-before-completion` whenever their conditions actually apply
```

- [ ] **Step 3: Run validation to confirm the old routing language is gone**

Run:
```bash
rg -n "before ANY response|1% chance|Invoke Skill tool|Create TodoWrite|About to EnterPlanMode|Invoke brainstorming skill" using-superpowers/SKILL.md
```

Expected: no matches.

Run:
```bash
rg -n "Deprecated|路由参考.md|brainstorming|writing-plans|executing-plans|test-driven-development|verification-before-completion" using-superpowers/SKILL.md
```

Expected: matches confirming the deprecation note and new routing pointers.

- [ ] **Step 4: Commit**

```bash
git add using-superpowers/SKILL.md
git commit -m "docs: deprecate using-superpowers entry skill"
```

### Task 4: Make `brainstorming` explicitly support L1 and L2

**Files:**
- Modify: `brainstorming/SKILL.md`
- Validate: `brainstorming/SKILL.md`

- [ ] **Step 1: Write the failing validation check**

Run:
```bash
rg -n "You MUST use this before any creative work|EVERY project|The terminal state is invoking writing-plans|Write design doc|spec|full" brainstorming/SKILL.md
```

Expected: matches showing the current single-depth, full-workflow behavior.

- [ ] **Step 2: Update the description and hard-gate to support L1 and L2**

Replace the frontmatter description:
```markdown
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
```

with:
```markdown
description: "Use to clarify intent and approach before implementation. Supports lightweight brainstorming for Level 1 tasks and full spec-driven brainstorming for Level 2 tasks."
```

Replace the current hard-gate block:
```markdown
<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>
```

with:
```markdown
<HARD-GATE>
Do not take implementation action until you have done enough discussion for the current workflow depth.
- For Level 1, get enough alignment on goal, constraints, and approach to proceed safely.
- For Level 2, present the design and get approval before implementation planning.
</HARD-GATE>
```

- [ ] **Step 3: Replace the checklist and terminal-state language with a split-depth model**

Replace the checklist block:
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

with:
```markdown
1. **Explore project context** — check files, docs, recent context
2. **Ask clarifying questions** — one at a time, understand purpose, constraints, and success criteria
3. **Propose 2-3 approaches** — with trade-offs and your recommendation
4. **Choose workflow depth**
   - **Level 1:** give a short in-conversation plan and confirm it is enough to proceed
   - **Level 2:** present the design in sections and get approval before documenting it
5. **For Level 1:** proceed directly to implementation after alignment
6. **For Level 2:** write design doc, self-review it, get user review, then invoke `writing-plans`
```

Replace:
```markdown
**The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.
```

with:
```markdown
**Terminal states depend on workflow depth.**
- **Level 1:** finish with a short plan in the conversation, then proceed directly to implementation.
- **Level 2:** invoke `writing-plans` after the design doc is approved.
```

- [ ] **Step 4: Replace the process and after-design sections so Level 1 no longer requires spec writing**

Edit the process sections so they clearly state:
- Level 1 stops after enough alignment and a mini-plan
- Level 2 continues through design doc, self-review, user review, and `writing-plans`
- references to "every project" and mandatory spec writing are removed

Use this exact replacement paragraph for the documentation section:
```markdown
**Documentation:**

- **Level 1:** Do not write a formal spec by default. Keep the plan in the conversation unless the user explicitly wants a document.
- **Level 2:** Write the validated design (spec) to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - (User preferences for spec location override this default)
- Commit the design document to git when a Level 2 spec is written.
```

Use this exact replacement paragraph for the implementation section:
```markdown
**Implementation:**

- **Level 1:** After the user agrees the lightweight plan is sufficient, proceed directly to implementation.
- **Level 2:** Invoke the writing-plans skill to create a detailed implementation plan.
```

- [ ] **Step 5: Run validation to confirm the new split-depth behavior exists**

Run:
```bash
rg -n "Level 1|Level 2|lightweight|writing-plans|formal spec|mini-plan|proceed directly to implementation" brainstorming/SKILL.md
```

Expected: matches showing explicit L1/L2 behavior.

Run:
```bash
rg -n "EVERY project regardless of perceived simplicity|The terminal state is invoking writing-plans" brainstorming/SKILL.md
```

Expected: no matches.

- [ ] **Step 6: Commit**

```bash
git add brainstorming/SKILL.md
git commit -m "docs: split brainstorming into lightweight and full modes"
```

### Task 5: Final routing-consistency verification

**Files:**
- Validate: `路由参考.md`
- Validate: `using-superpowers/SKILL.md`
- Validate: `brainstorming/SKILL.md`
- Validate: `writing-plans/SKILL.md`
- Validate: `executing-plans/SKILL.md`

- [ ] **Step 1: Confirm the new routing model is visible and the old one is gone**

Run:
```bash
rg -n "plan-only mode|EnterPlanMode|before ANY response|1% chance|Create TodoWrite" 路由参考.md using-superpowers/SKILL.md brainstorming/SKILL.md
```

Expected: no matches.

Run:
```bash
rg -n "Level 0|Level 1|Level 2|lightweight|writing-plans|executing-plans|finishing-a-development-branch" 路由参考.md using-superpowers/SKILL.md brainstorming/SKILL.md writing-plans/SKILL.md executing-plans/SKILL.md
```

Expected: matches showing the new distributed routing model.

- [ ] **Step 2: Manually read the edited routing files end-to-end**

Read these files fully and confirm:
```text
- routing guidance now lives outside a mandatory entry skill
- L1 and L2 branching is explicit and non-contradictory
- downstream handoff to writing-plans remains only for L2
- no accidental reintroduction of heavy universal gating
```

- [ ] **Step 3: Commit the final pass**

```bash
git add 路由参考.md using-superpowers/SKILL.md brainstorming/SKILL.md
git commit -m "chore: complete phase 2 routing-depth simplification"
```
