---
name: Testing
description: Standards for unit, integration, and end-to-end tests across the monorepo.
applyTo: "**/*.{spec,test}.{ts,tsx,js,jsx}"
---

# Testing instructions

- Follow the test runner and conventions already configured in the affected project.
- Tests must verify observable behavior, not private implementation details unless necessary.
- Keep tests deterministic; inject seeded or fake random sources and fake clocks.
- Cover normal paths, boundary values, invalid input, authorization failures, and error handling.
- Avoid network calls and dependencies on live third-party services.
- Use isolated fixtures and clean up resources.
- Do not weaken assertions, skip failing tests, or increase timeouts to hide defects.
- Do not use production data or credentials in tests.
- When a defect is fixed, add a regression test that fails before the fix where practical.
- Report the exact commands executed and any tests not run.
