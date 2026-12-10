---
name: Implement Jira issue
description: Implement an approved Jira issue in a focused change and prepare it for human review.
agent: agent
---

Implement Jira issue `${input:issueKey:Enter Jira issue key, e.g. OSE-123}`.

Before editing:
1. Read the issue using Jira MCP if available and authorized. Otherwise ask me for its description and acceptance criteria.
2. Read the repository-wide and applicable path-specific instructions.
3. Inspect the relevant code, tests, docs, and ADRs.
4. Summarize the scope and provide a concise plan.
5. Stop for approval if the issue is ambiguous, cross-cutting, security-sensitive, changes an OSE rule interpretation, or requires a new dependency.

After approval:
- Work only within the issue scope.
- Use a dedicated branch containing the Jira key if branch creation is part of the approved workflow.
- Implement tests and documentation.
- Run relevant lint, tests, and builds.
- Review the diff for unrelated changes and secrets.

Do not merge a PR, push to main, bypass CI, or close/transition the Jira issue. Do not claim to have created a branch, commit, PR, or Jira update unless it actually happened.

Final report:
- Summary.
- Files changed.
- Tests and exact results.
- Acceptance criteria status.
- Risks and follow-up work.
- Suggested PR title and description.
