---
name: Frontend — Angular
description: Standards for Angular application code, templates, routing, state, and accessibility.
applyTo: "apps/web/**/*.{ts,html,scss,css}"
---

# Frontend instructions

- Use the Angular version and conventions already present in the repository. Do not upgrade Angular as part of an unrelated task.
- Prefer standalone components and the project's established Angular style.
- Keep components focused on presentation and orchestration; move reusable business logic into services or domain libraries.
- Do not implement authoritative OSE rule resolution in the browser. The backend/game engine owns authoritative outcomes for persisted sessions.
- Treat all API responses and browser storage as untrusted input.
- Use typed API contracts. Avoid `any`.
- Follow the repository's established approach for signals, RxJS, forms, routing, and state management; do not introduce a second state-management library without approval.
- Use reactive forms for non-trivial forms when consistent with the project.
- Handle loading, empty, success, and error states explicitly.
- Ensure keyboard accessibility, visible focus, semantic HTML, labels, and sensible screen-reader behavior.
- Do not rely on color alone to communicate game state.
- Keep narrative content separate from layout and component implementation.
- Do not put secrets, private API keys, or privileged credentials in frontend code.
- Add component/service tests for meaningful behavior changes.
- Add or update accessibility and E2E coverage when a user journey changes.
- Run the configured lint, test, and build commands for the affected project.
