# Ezz Agent — Codex Skill

An English-language Codex skill for managing a GitHub-connected project with an isolated testing branch, project-aware Git strategy, quality checks, pull requests, preview deployments, explicit primary-branch approval, release notes, and safe rollback procedures.

## Install for your user account

Extract the `ezz-agent` folder into your user skills directory:

```bash
mkdir -p ~/.agents/skills
unzip Ezz-Agent-Codex-Skill.zip -d ~/.agents/skills
```

The resulting path should be:

```text
~/.agents/skills/ezz-agent/SKILL.md
```

## Install for one repository only

Extract the `ezz-agent` folder into the repository's `.agents/skills` directory:

```bash
mkdir -p .agents/skills
unzip Ezz-Agent-Codex-Skill.zip -d .agents/skills
```

The resulting path should be:

```text
<repository>/.agents/skills/ezz-agent/SKILL.md
```

## Use in Codex

- Invoke explicitly with `$ezz-agent` when asking Codex to use the workflow.
- You can also open the skill picker with `/skills` and select **Ezz Agent**.
- Codex may discover the skill automatically for matching GitHub repository tasks.
- If it does not appear after installation, restart Codex and check the folder path.

## Core behavior

- The default staging/testing branch is `ezz-agent`.
- The agent may use `ezz-agent/<feature-slug>` when the repository or feature benefits from isolation.
- It verifies changes and reports the branch, commit, PR, checks, and preview evidence.
- It does **not** merge into the repository's primary/default branch without your explicit approval for the specific change.
- Rollback is performed through an auditable revert, never by rewriting shared history.

## Important

This skill provides instructions; it does not grant GitHub access by itself. Codex must already have an authenticated Git remote, GitHub integration, or another authorized GitHub workflow available. A preview deployment is available only when the project has an existing working preview configuration.

## Format reference

This package follows the Codex/agent skill directory format documented at:

https://learn.chatgpt.com/docs/build-skills
