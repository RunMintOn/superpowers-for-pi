---
name: brainstorming
description: "Use to clarify intent and approach before implementation. Supports lightweight brainstorming for Level 1 tasks and full spec-driven brainstorming for Level 2 tasks."
---

# Brainstorming Ideas Into Designs

Use this skill when implementation should be preceded by discussion, but match the process depth to the task.

<HARD-GATE>
Do not take implementation action until you have done enough discussion for the current workflow depth.
- For Level 1, get enough alignment on goal, constraints, and approach to proceed safely.
- For Level 2, present the design and get approval before implementation planning.
</HARD-GATE>

## Workflow Depth

- **Level 1 — Lightweight brainstorming:** short clarification, compare 2-3 approaches if useful, give a mini-plan in the conversation, then proceed directly to implementation.
- **Level 2 — Full brainstorming:** clarify the problem, design the solution, write a spec, get review, then hand off to `writing-plans`.

## Checklist

You MUST complete these in order:

1. **Explore project context** — check files, docs, and recent context
2. **Ask clarifying questions** — one at a time, understand purpose, constraints, and success criteria
3. **Propose 2-3 approaches** — with trade-offs and your recommendation
4. **Choose workflow depth**
   - **Level 1:** give a short in-conversation plan and confirm it is enough to proceed
   - **Level 2:** present the design in sections and get approval before documenting it
5. **For Level 1:** proceed directly to implementation after alignment
6. **For Level 2:** write design doc, self-review it, get user review, then invoke `writing-plans`

## Process Flow

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose approaches" [shape=box];
    "Choose L1 or L2" [shape=diamond];
    "Give mini-plan" [shape=box];
    "Present design sections" [shape=box];
    "Write design doc" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans" [shape=doublecircle];
    "Proceed to implementation" [shape=doublecircle];

    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose approaches";
    "Propose approaches" -> "Choose L1 or L2";
    "Choose L1 or L2" -> "Give mini-plan" [label="L1"];
    "Give mini-plan" -> "Proceed to implementation";
    "Choose L1 or L2" -> "Present design sections" [label="L2"];
    "Present design sections" -> "Write design doc";
    "Write design doc" -> "User reviews spec?";
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans" [label="approved"];
}
```

**Terminal states depend on workflow depth.**
- **Level 1:** finish with a short plan in the conversation, then proceed directly to implementation.
- **Level 2:** invoke `writing-plans` after the design doc is approved.

## The Process

**Understanding the task:**
- Check the current project state first
- Ask only enough questions to reduce ambiguity materially
- Prefer multiple-choice questions when practical
- Keep one question per message when a topic needs active refinement

**Exploring approaches:**
- Propose 2-3 reasonable approaches when choice matters
- Lead with your recommendation and why
- Skip fake alternatives when one path is obviously best and low-risk

**Level 1 guidance:**
- Keep the discussion short and practical
- Produce a mini-plan in the conversation
- Do not require a formal spec by default
- Once the user agrees the plan is sufficient, proceed directly to implementation

**Level 2 guidance:**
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
- **Level 1:** After the user agrees the lightweight plan is sufficient, proceed directly to implementation.
- **Level 2:** Invoke the writing-plans skill to create a detailed implementation plan.

## Key Principles

- Match workflow depth to task complexity and risk
- One question at a time when refining unclear requirements
- Prefer the lightest process that still avoids confusion and rework
- Keep Level 1 conversational and fast
- Keep Level 2 explicit and reviewable
