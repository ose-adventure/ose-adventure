---
name: Adventure Engine — scenes and choices
description: Standards for structured adventure content, scene navigation, conditions, and effects.
applyTo: "packages/adventure-engine/**/*.ts,packages/game-content/**/*"
---

# Adventure engine instructions

- Model an adventure as structured, versioned content rather than hard-coded UI navigation.
- Keep scene graph traversal and choice eligibility separate from OSE rule resolution.
- Represent preconditions and effects explicitly; avoid arbitrary executable JavaScript in authored adventure data.
- Validate references, required fields, condition operands, effect payloads, and transition targets.
- Define deterministic evaluation order for conditions and effects.
- Ensure a choice cannot bypass server-side authorization or authoritative game rules.
- Preserve immutable published adventure versions for active sessions.
- Provide validation for missing targets, unreachable scenes, invalid loops where prohibited, and dead ends where not intentional.
- Keep narrative prose and game mechanics in separate fields.
- Do not copy protected adventure text or setting material.
- Add tests for branching, locked choices, failed checks, terminal scenes, and malformed adventure data.
