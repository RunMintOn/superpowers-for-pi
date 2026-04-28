# Phase 3 Alignment Plan

**Goal:** Reduce the remaining instruction-strength conflicts so the workflow reads more consistently to an LLM, without redesigning the overall skill structure.

## Scope

This pass is intentionally small. It focuses only on the highest-value cleanup:

1. unify skill naming
2. align workflow-depth authority with `AGENTS.md`
3. make finishing conditional instead of always required
4. fix the broken `testing-anti-patterns` reference

## Planned changes

### 1. Normalize skill names
Update remaining `superpowers:...` references to the real local skill names:
- `writing-plans`
- `executing-plans`
- `finishing-a-development-branch`

### 2. Clarify control boundaries
Add a short rule where needed:
- `AGENTS.md` decides workflow depth
- skills execute the selected workflow
- a skill's hard rules apply only when that skill is actually relevant and chosen

### 3. Lighten `executing-plans`
Change the finishing handoff from mandatory to conditional:
- use `finishing-a-development-branch` only when branch/integration completion is actually needed
- otherwise stop after execution + verification

### 4. Fix the TDD file reference
In `test-driven-development/SKILL.md`, replace:
- `@testing-anti-patterns.md`

with:
- `testing-anti-patterns.md`

## Files likely to change
- `../AGENTS.md`
- `executing-plans/SKILL.md`
- `writing-plans/SKILL.md`
- `brainstorming/SKILL.md` (only if needed for naming cleanup)
- `test-driven-development/SKILL.md`

## Validation
After edits:
- search for remaining `superpowers:` references in active skills
- search for `@testing-anti-patterns.md`
- read edited files once to make sure wording still matches current L0/L1/L2 routing

## Not in this pass
- no major rewrite of `brainstorming`
- no major rewrite of `writing-plans`
- no tone cleanup of every `MUST` / `REQUIRED` yet
- no deletion of deprecated files beyond what is already decided
