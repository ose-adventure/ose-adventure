---
name: Security and privacy
description: Security rules for authentication, user data, public APIs, secrets, and dependencies.
applyTo: "apps/api/**/*,apps/web/**/*,packages/**/*"
---

# Security instructions

- Treat all client input, uploaded content, query parameters, and persisted user content as untrusted.
- Enforce authorization on the server for every user-owned resource and every state-changing action.
- Do not expose secrets, tokens, passwords, private keys, or connection strings in code or logs.
- Do not put privileged credentials in Angular/browser code.
- Validate and constrain user-authored adventure content; never execute arbitrary code from content records.
- Avoid mass-assignment vulnerabilities: explicitly map allowed fields.
- Consider XSS, CSRF, injection, IDOR, brute force, abuse, and denial-of-service risks when changing public endpoints.
- Use least privilege for database accounts and integrations.
- Do not disable security controls to make development or tests easier.
- Flag security-sensitive changes for human review.
