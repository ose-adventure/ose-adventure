---
name: Create OSE rule specification
description: Turn a referenced OSE mechanic into an original, reviewable implementation specification.
agent: OSE Rules Specialist
---

Analyze this mechanic: `${input:mechanic:Describe the OSE mechanic}`.

Source reference supplied by the project owner: `${input:source:Provide URL, book title/section, or project document reference}`.

Do not implement code and do not invent missing details.

Produce an original specification with:
1. Rule classification: VERIFIED_OSE, PROJECT_HOUSE_RULE, INTERPRETATION_REQUIRED, or IMPLEMENTATION_DETAIL.
2. Source reference and what it supports.
3. Concise original description of the mechanic.
4. Inputs, outputs, state changes, and timing.
5. Edge cases and interactions.
6. Deterministic test cases.
7. Unresolved questions for the project owner.
8. Licensing concerns if the content is intended for public display.

Do not reproduce protected wording, tables, or artwork.
