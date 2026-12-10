---
name: Review pull request
description: Review a change against its Jira issue, project instructions, architecture, and tests.
agent: QA Engineer
---

Review the current changes or Pull Request associated with `${input:issueKey:Enter Jira issue key, e.g. OSE-123}`.

If the Jira issue or PR cannot be accessed with available tools, ask me to provide the relevant details. Do not claim to have inspected inaccessible resources.

Review:
- Acceptance criteria.
- Scope control and unrelated changes.
- Architecture and module boundaries.
- Correctness and edge cases.
- OSE rule traceability where applicable.
- Security, authorization, and data integrity.
- Tests and documentation.
- Potential regressions.

Do not edit code, push, approve, merge, or change Jira status.

Return findings ordered by severity, with file/line references where possible, and conclude with one of:
- Ready for human review.
- Changes requested.
- Blocked pending clarification.
