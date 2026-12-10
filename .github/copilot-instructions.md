# OSE Adventure — GitHub Copilot Instructions

## 1. Product context

OSE Adventure is a public web application for solo, choice-driven adventures inspired by the Old-School Essentials (OSE) tabletop role-playing game. One player controls one player character. The application provides narrative scenes, choices, exploration, encounters, combat, inventory, character progression, and persistent game sessions.

The product is not a multiplayer game in its initial scope. Do not design party-management or real-time multiplayer features unless a Jira issue explicitly requests them.

## 2. Intended technology (planned baseline)

- Frontend: Angular + TypeScript.
- Backend: NestJS + TypeScript.
- Database: MongoDB.
- ODM: Mongoose.
- Monorepo: Nx.
- API: REST.
- Unit/integration testing: Jest (or the framework configured by the repository).
- End-to-end testing: Playwright.
- CI: GitHub Actions.
- Work tracking: Jira.
- IDE/agent environment: Visual Studio Code + GitHub Copilot.

Important: this is the intended stack, not permission to invent configuration. Inspect the repository and package manifests first. If a technology or version has not yet been installed or selected, report that rather than assuming it exists.

## 3. Source of truth and decision hierarchy

Before changing code:
1. Read this file.
2. Read applicable files under `.github/instructions/`.
3. Read the relevant architecture and product documents under `docs/`.
4. Inspect the current implementation, package manifests, Nx configuration, tests, and CI workflows.
5. Check the Jira issue and its acceptance criteria when Jira context is available.

Existing code and accepted Architecture Decision Records (ADRs) are authoritative unless the issue explicitly changes them. Do not silently override an accepted decision. If documentation conflicts with implementation, report the discrepancy and ask for a decision when it affects scope or architecture.

## 4. Architecture principles

- Keep `game-engine` independent of Angular, NestJS, MongoDB, HTTP, and UI concerns.
- Keep `adventure-engine` independent of Angular and infrastructure.
- Keep domain logic separate from persistence and transport layers.
- Keep shared contracts explicit and versionable.
- Prefer small cohesive modules and clear boundaries.
- Use dependency injection at application/infrastructure boundaries.
- Avoid circular dependencies.
- Avoid premature abstractions, speculative features, and unnecessary packages.
- Do not introduce a new architectural pattern or dependency without explaining why.
- Do not move files or rename public interfaces outside the requested scope without approval.

The proposed directory names are targets only. Follow the actual Nx project structure once it exists.

## 5. Game rules and intellectual property

- The target ruleset is Old-School Essentials, not D&D 5e.
- Do not import assumptions from D&D 5e, later editions, or other retroclones.
- Never invent a rule and present it as an official OSE rule.
- Distinguish clearly between: (a) verified OSE rule, (b) project house rule, (c) unresolved interpretation, and (d) implementation choice.
- Record a source reference for every rules mechanic that is implemented.
- If the source is ambiguous or unavailable, stop and raise a question rather than guessing.
- Do not copy or reproduce protected rulebook text, tables, artwork, layout, or substantial expressive content without confirmed permission.
- Implement mechanics in original wording and original code. Keep source notes factual and concise.
- Do not assume that online availability means permission to republish content.
- Flag licensing questions before any public release of rules text, adventure material, monsters, items, or other third-party content.

## 6. Narrative and adventure model

- Treat adventures as structured content, not hard-coded UI flows.
- A scene may contain narrative text, choices, preconditions, actions/effects, checks, encounters, and transitions.
- Keep narrative content separate from game-rule resolution.
- Do not let client-side state be authoritative for outcomes that affect a saved game.
- Preserve the version of an adventure used by an existing game session.
- Do not silently change the meaning of an already-published adventure version.
- Validate scene references and detect unreachable scenes, invalid transitions, and missing content where practical.

## 7. TypeScript and code quality

- Respect TypeScript strictness and the repository's existing lint/format configuration.
- Prefer explicit, narrow types over `any`.
- Use `unknown` plus validation when handling untrusted data.
- Validate external input at API and content boundaries.
- Handle errors deliberately; do not swallow exceptions.
- Avoid logging credentials, tokens, personal data, or full private game-state payloads.
- Keep functions focused and names domain-specific.
- Add comments for non-obvious rules or invariants, not for self-evident code.
- Do not suppress lint or compiler errors merely to make CI pass.

## 8. Security and public application requirements

- Assume API requests, browser state, and user-provided adventure content are untrusted.
- Enforce authorization on the server for every user-owned resource.
- Never trust the client to calculate authoritative dice results, combat outcomes, hit points, inventory changes, or saved progress.
- Do not expose secrets in source code, logs, fixtures, documentation, or frontend bundles.
- Use environment variables or the repository's approved secret-management mechanism.
- Apply least privilege to database users and external integrations.
- Consider rate limiting, input validation, secure session handling, and abuse cases when changing authentication or public endpoints.
- Do not weaken CORS, authentication, authorization, validation, or security headers to make a test pass.
- Do not run destructive database operations against shared or production environments.

## 9. Testing requirements

- Add or update tests for every meaningful behavior change.
- Game-rule tests must be deterministic: inject or otherwise control randomness and time.
- Cover boundary values, invalid inputs, and failure paths.
- Do not make tests depend on live external services.
- Use isolated test data and a dedicated test database where integration tests require MongoDB.
- Run the narrowest relevant tests first, then the broader checks configured by the repository.
- Report exactly which commands were run and whether they passed. Never claim a test passed if it was not run.

## 10. Jira and Git workflow

- Use the Jira issue key in branch names, commits, and Pull Request titles when an issue key is supplied (for example `OSE-123`).
- Keep changes limited to the issue's scope.
- Do not create, edit, transition, assign, or close Jira issues unless the user explicitly asks for that action.
- Do not merge Pull Requests.
- Do not push to `main` or commit directly to `main`.
- Do not bypass branch protection or CI checks.
- Before creating a branch, commit, push, or Pull Request, follow the user's requested workflow and ask if authorization is unclear.
- Never claim Jira or GitHub was updated unless the corresponding tool/action confirms success.

## 11. Agent operating protocol

For implementation tasks:
1. Summarize the issue and acceptance criteria.
2. Inspect relevant code and documentation.
3. Identify assumptions, dependencies, and risks.
4. Present a short implementation plan before broad changes.
5. Implement only the approved scope.
6. Add/update tests and documentation.
7. Run relevant checks.
8. Review the diff for unrelated changes, secrets, generated files, and accidental content copying.
9. Report files changed, commands run, results, limitations, and follow-up work.

For analysis or planning tasks, do not edit files unless explicitly requested.

If requirements conflict, acceptance criteria are incomplete, or a rules interpretation is unresolved, stop and ask a focused question.

## 12. Communication

- Communicate with the project owner in Spanish unless asked otherwise.
- Keep code identifiers, filenames, API names, and technical documentation in English unless the project explicitly chooses another convention.
- Explain important trade-offs concisely.
- Clearly label assumptions and recommendations.

## Product documentation

The following documents define the functional baseline of OSE Adventure:

- `docs/product/product-vision.md`
- `docs/product/functional-requirements.md`
- `docs/product/functional-decisions.md`
- `docs/product/mvp-scope.md`
- `docs/product/glossary.md`
- `docs/product/roadmap.md`

All agents must:

- Respect approved functional decisions (DF-XXX).
- Reference functional requirements (RF-XXX-XX) when applicable.
- Respect the approved MVP scope.
- Distinguish approved requirements from proposals.
- Never implement post-MVP functionality without explicit approval.
- Never resolve pending product decisions unilaterally.
- Report conflicts between Jira issues and product documentation.
- Request clarification when requirements are ambiguous.
- Use the terminology defined in the product glossary.
- Keep documentation up to date with any approved changes.