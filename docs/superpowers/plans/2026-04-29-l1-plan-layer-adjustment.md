# L1 Plan Layer Adjustment

**Goal:** Add the missing middle layer so Level 1 produces a short written plan without requiring a spec, while Level 2 remains the only level that writes a spec and uses `writing-plans`.

## Planned changes

### 1. Adjust `AGENTS.md`
Clarify the three levels as:
- L0: direct handling
- L1: lightweight brainstorming + short written plan
- L2: full brainstorming + spec + detailed plan

### 2. Adjust `brainstorming/SKILL.md`
Make the outputs explicit:
- L1 writes a short plan document or short written plan artifact, but not a spec
- L2 writes a spec and then hands off to `writing-plans`

### 3. Keep `writing-plans` unchanged
It remains the detailed planning skill for the most complex path only.

## Files to change
- `../AGENTS.md`
- `brainstorming/SKILL.md`

## Validation
After edits:
- search for L1 wording in both files
- confirm L1 mentions a short written plan and no spec
- confirm L2 still mentions spec + `writing-plans`
