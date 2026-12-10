# Copilot agent setup

This directory documents the repository's Copilot customization.

## Files

- `.github/copilot-instructions.md`: repository-wide rules.
- `.github/instructions/*.instructions.md`: path-scoped rules.
- `.github/agents/*.agent.md`: specialist agents.
- `.github/prompts/*.prompt.md`: reusable task prompts.

## Initial setup in VS Code

1. Open the repository root as the VS Code workspace.
2. Ensure GitHub Copilot and GitHub Copilot Chat are installed and signed in.
3. Open Chat in Agent mode.
4. Open the agent picker and verify that Architect, OSE Rules Specialist, Frontend Developer, Backend Developer, and QA Engineer are listed.
5. If an agent does not appear, run Developer: Reload Window and check the file extension and YAML frontmatter.
6. Verify repository instructions are being included in Copilot Chat. Ask Copilot to summarize the project constraints and compare the answer with `.github/copilot-instructions.md`.
7. Test a read-only agent first (Architect or QA Engineer) before allowing an implementation task.

## Important operating boundaries

Copilot instructions and agent profiles are guidance, not a security boundary. Enforce important restrictions with GitHub branch rules, repository permissions, protected environments, CI checks, and human review.

- Never give an agent permission to merge its own PR.
- Do not store Jira, GitHub, MongoDB, or deployment credentials in this repository.
- Use OAuth and least-privilege access for MCP integrations.
- Review any requested MCP permission scopes before granting them.
- Do not allow agents to operate against production databases.

## Jira MCP

The Jira prompts assume a Jira MCP connection is available in the active Copilot environment. If it is not configured, agents must ask for the issue text rather than claiming to have read Jira.

Do not hard-code a Jira MCP server tool name into prompts. Tool names can vary by client and server version.

## First validation exercise

Use `analyze-jira-issue.prompt.md` on a small, read-only Jira issue. Then ask QA Engineer to review a deliberately small code change. Only after these checks should you use `implement-jira-issue.prompt.md`.

## Maintenance

Update these instructions when:
- An ADR changes.
- The stack or repository layout changes.
- A new security or licensing requirement is approved.
- A new agent role is introduced.
- CI commands or test conventions change.
