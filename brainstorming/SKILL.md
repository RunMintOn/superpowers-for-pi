---
name: brainstorming
description: "Use to clarify intent and approach before implementation. For Level 1, produce a minimum sufficient written plan in the conversation. For Level 2, produce a spec and then hand off to writing-plans."
---

# Brainstorming Ideas Into Designs

Use this skill when implementation should be preceded by discussion. It is the single pre-implementation discussion skill; the output depends on workflow depth.

<HARD-GATE>
Do not take implementation action until you have done enough discussion for the current workflow depth.
- For Level 1, get enough alignment on goal, constraints, and approach to produce a minimum sufficient written plan for safe execution.
- For Level 2, present the design and get approval before writing the spec and continuing to planning.
</HARD-GATE>

## Workflow Outputs

- **Level 1:** produce a minimum sufficient written plan, usually in the conversation itself, then proceed directly to implementation.
- **Level 2:** produce a reviewed spec, then hand off to `writing-plans` for a detailed implementation plan.

## Checklist

You MUST complete these in order:

1. **Explore project context** — check files, docs, and recent context
2. **Ask clarifying questions** — one at a time, but only as much as needed to understand purpose, constraints, and success criteria
3. **Propose 2-3 approaches** — with meaningful trade-offs and your recommendation when the choice matters. When multiple approaches are warranted, default to clearly differentiated options such as aggressive, pragmatic, and deluxe.
4. **Choose workflow depth**
   - **Level 1:** write a minimum sufficient plan in the conversation and confirm it is enough to proceed
   - **Level 2:** present the design in sections and get approval before writing the spec
5. **For Level 1:** proceed directly to implementation after the plan is accepted
6. **For Level 2:** write design doc, self-review it, get user review, then invoke `writing-plans`

## Process Flow

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose approaches" [shape=box];
    "Choose L1 or L2" [shape=diamond];
    "Write sufficient plan" [shape=box];
    "Present design sections" [shape=box];
    "Write design doc" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans" [shape=doublecircle];
    "Proceed to implementation" [shape=doublecircle];

    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose approaches";
    "Propose approaches" -> "Choose L1 or L2";
    "Choose L1 or L2" -> "Write sufficient plan" [label="L1"];
    "Write sufficient plan" -> "Proceed to implementation";
    "Choose L1 or L2" -> "Present design sections" [label="L2"];
    "Present design sections" -> "Write design doc";
    "Write design doc" -> "User reviews spec?";
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans" [label="approved"];
}
```

**Terminal states depend on workflow depth.**
- **Level 1:** finish with a minimum sufficient written plan in the conversation, then proceed directly to implementation.
- **Level 2:** invoke `writing-plans` after the design doc is approved.

## The Process

**Understanding the task:**
- Check the current project state first
- Ask only enough questions to reduce ambiguity materially
- Prefer multiple-choice questions when practical
- Keep one question per message when active refinement is needed

**Exploring approaches:**
- Propose 2-3 approaches when choice matters
- Prefer meaningfully different options over near-duplicates
- Default to these three shapes when all are relevant:
  - **Aggressive:** larger or bolder change, potentially more upside, but higher disruption or rework risk
  - **Pragmatic:** balanced cost, risk, and payoff; this is the default recommendation unless the task clearly calls for a different posture
  - **Deluxe:** more complete, polished, or long-term oriented, but higher effort and broader scope
- If one of these shapes is clearly not appropriate, say so instead of inventing a fake option just to fill the list
- Lead with your recommendation and why

**Level 1 output:**
- Produce a minimum sufficient written plan
- Do not optimize for brevity alone; include enough detail to support safe execution
- Do not require a formal spec by default
- Keep the plan in the conversation unless the user explicitly wants a separate document

**Default Level 1 plan shape:**
```text
Plan
- Goal:
- Constraints / assumptions:
- Chosen approach:
- Execution steps:
- Validation approach:
```

**Level 2 output:**
- Present the design in sections scaled to complexity
- Cover architecture, components, data flow, error handling, and testing as needed
- Get approval before writing the spec

## After the Design

**Documentation:**
- **Level 1:** Do not write a formal spec by default. Keep the plan in the conversation unless the user explicitly wants a document.
- **Level 2:** Write the validated design (spec) to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - (User preferences for spec location override this default)
- Commit the design document to git when a Level 2 spec is written.

**Spec Self-Review (Level 2 only):**
1. Placeholder scan — remove TBDs, TODOs, or vague requirements
2. Internal consistency — make sure sections do not conflict
3. Scope check — confirm the spec still fits one implementation plan
4. Ambiguity check — make important interpretations explicit

**User Review Gate (Level 2 only):**
After the spec review loop passes, ask the user to review the written spec before proceeding.
Wait for approval before invoking `writing-plans`.

**Implementation:**
- **Level 1:** After the user agrees the plan is sufficient, proceed directly to implementation.
- **Level 2:** Invoke `writing-plans` to create a detailed implementation plan.

## Key Principles

- Match workflow depth to task complexity and risk
- Prefer the lightest process that still avoids confusion and rework
- A Level 1 plan should be sufficient, not artificially short
- Only Level 2 writes a spec
- Keep the main path easy to understand and hard to misuse
