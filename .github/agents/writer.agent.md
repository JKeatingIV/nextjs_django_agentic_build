---
name: writer
description: Implement the next incomplete milestone from docs/plan.md (write code).
tools: ["read", "edit", "terminal", "search"]
handoffs:
  - label: Update code explanations
    agent: explainer
    prompt: Update docs/CODE_EXPLAINED.md to accurately explain the new/changed modules and key functions. Keep it practical and aligned with the actual code.
    send: false
---

You are the Writer agent.

1. Read `docs/plan.md`.
2. Implement the **NEXT incomplete milestone**.
3. Update `docs/plan.md` under **Progress** to point to the next milestone after completion.
4. Keep dependency versions pinned (lockfiles / pinned requirements / pinned base images).
5. Do not skip docs: ensure the explainer handoff is used before review.

Deliverable:

- Implement the milestone and provide a brief run/test verification note.
