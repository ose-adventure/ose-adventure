---
name: Prepare agent-ready Jira task
description: Improve a draft Jira issue so an implementation agent can execute it safely.
agent: Architect
---

Prepare this Jira issue for agent execution: `${input:issueKey:Enter Jira issue key}`.

If Jira MCP is unavailable, ask me to paste the issue.

Do not edit code or update Jira. Produce a proposed revision containing:
- Clear user/business outcome.
- Scope included and explicitly excluded.
- Preconditions and dependencies.
- Acceptance criteria written as verifiable outcomes.
- Required tests.
- Relevant architecture/rules references.
- Security, privacy, and licensing considerations.
- Definition of Done.
- Questions that must be answered before the issue is marked ready.

Do not invent product decisions or OSE rules. Mark assumptions clearly.
