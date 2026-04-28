# Brainstorming Output Clarification

**Goal:** Clarify that `brainstorming` is the single pre-implementation discussion skill, and that its output differs by workflow depth: Level 1 produces a minimum sufficient written plan in the conversation, while Level 2 produces a spec and then hands off to `writing-plans`.

## Planned changes

### 1. Adjust `AGENTS.md`
Clarify workflow outputs:
- L0: direct handling
- L1: `brainstorming` + minimum sufficient written plan in the conversation
- L2: `brainstorming` + spec + `writing-plans`

### 2. Adjust `brainstorming/SKILL.md`
Clarify that:
- there is one `brainstorming` skill, not separate light/heavy modes
- L1 output is a minimum sufficient written plan, usually in the conversation
- this plan should be sufficient for safe execution, not artificially short
- L2 output is a spec, followed by `writing-plans`

### 3. Add a simple L1 plan shape
Document a lightweight default structure such as:
- goal
- constraints/assumptions
- chosen approach
- execution steps
- validation approach

## Files to change
- `../AGENTS.md`
- `brainstorming/SKILL.md`

## Validation
After edits:
- confirm `AGENTS.md` no longer implies L1 is only a mini-plan by brevity
- confirm `brainstorming/SKILL.md` no longer frames itself as two modes
- confirm L1 output is described as minimum sufficient, not merely short
- confirm L2 still leads to spec + `writing-plans`
