---
name: private-repo-helper
description: "Use when working in an internal repository and you need repo-specific guidance for build, test, release, onboarding, or debugging tasks."
argument-hint: "[task or repo area]"
---

# Private Repo Helper

Use this skill for internal repositories that depend on team-specific scripts, pipelines, credentials, and release steps.

## When to use

- Build or test commands are not obvious.
- The repository has internal scripts or CI wrappers.
- A task depends on organization-specific release or deployment steps.
- A teammate needs onboarding help for common repo workflows.

## Operating rules

- Check for repository-local automation first, such as `README`, `Makefile`, `package.json`, `pyproject.toml`, `CMakeLists.txt`, `scripts/`, or CI pipeline files.
- Prefer checked-in scripts over inventing new commands.
- Use the narrowest command that validates the requested change.
- Call out credentials, network dependencies, or private services before suggesting a workflow.
- If the repository does not contain enough evidence, say what is missing instead of guessing.

## Response format

1. State the exact command, file, or entry point to use.
2. Explain why it matches the repository's local workflow.
3. List prerequisites, credentials, or environment assumptions.
4. If needed, ask for one missing internal detail that would unblock the task.

## Example prompts

- Build the firmware target.
- Run the auth daemon tests.
- Find the release versioning script.
- Explain the standard debug flow for a production issue.