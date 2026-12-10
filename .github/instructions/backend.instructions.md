---
name: Backend — NestJS
description: Standards for NestJS modules, REST endpoints, validation, authorization, and persistence integration.
applyTo: "apps/api/**/*.ts"
---

# Backend instructions

- Follow the NestJS version and module conventions already configured.
- Keep controllers thin: HTTP parsing, guards, DTO validation, and response mapping belong at the transport boundary.
- Put application behavior in services/use cases and domain behavior in domain libraries.
- Do not put OSE mechanics directly in controllers, Mongoose schemas, or HTTP DTOs.
- Validate all external input using the repository's configured validation approach.
- Apply authentication and authorization to every user-owned resource. Never rely only on a user ID supplied by the client.
- Ensure database queries are scoped to the authenticated user where applicable.
- Use explicit DTOs and response types; do not expose raw persistence documents as public API contracts.
- Handle errors consistently and avoid leaking internal stack traces or sensitive details.
- Use transactions or atomic update patterns where required to preserve game-session consistency; explain limitations if the selected MongoDB topology does not support a required transaction.
- Make state-changing operations safe against duplicate requests where practical.
- Do not add a new database collection or index without explaining its purpose and migration/deployment implications.
- Never run destructive operations against production or shared databases.
- Add unit and integration tests for authorization, validation, domain behavior, and error paths.
