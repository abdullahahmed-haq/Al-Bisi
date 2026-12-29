# Branch Strategy

## Purpose

Keep an always-recognizable testing lane named `ezz-agent` separate from the repository's primary/default branch. Choose the simplest branch layout that provides enough isolation for the current project and change.

## Branch roles

- **Primary branch**: the branch GitHub identifies as the repository default. It may be named `main`, `master`, or something else. Treat it as protected by the user's approval gate.
- **`ezz-agent`**: the long-lived staging/integration branch used for user testing and preview deployments. It is not the production branch.
- **`ezz-agent/<feature-slug>`**: optional short-lived working branch used when a feature benefits from isolation.

Do not rename the repository's primary branch to fit this convention.

## Decision guide

### Use `ezz-agent` directly when

- The change is small, atomic, and low risk.
- There is no concurrent agent work or unrelated in-flight feature.
- The repository allows direct pushes to this staging branch.
- The current working tree and commit ownership are clear.

### Use `ezz-agent/<feature-slug>` when

- The feature is large, risky, experimental, or long-running.
- Several features are being developed concurrently.
- The project needs independent review or preview deployments.
- The staging branch is protected from direct pushes.
- The change has separate acceptance criteria or may need to be abandoned without affecting other staged work.
- Repository conventions require pull requests for all branch updates.

Use concise lowercase kebab-case slugs. Avoid user-identifying or sensitive data in branch names.

## Lifecycle

1. Identify and fetch the correct GitHub remote. Discover the actual primary branch and check whether `ezz-agent` exists.
2. If `ezz-agent` does not exist, create it from the latest verified primary-branch commit without modifying the primary branch. Push the new staging branch only if remote permissions allow it.
3. If `ezz-agent` exists, fetch and inspect it. Do not reset it to the primary branch or discard its unique commits.
4. For direct workflow, commit only task-owned changes on `ezz-agent`, then push and open/update a PR from `ezz-agent` to the primary branch. Leave it open for user testing and approval.
5. For isolated workflow, branch from `ezz-agent` using `ezz-agent/<feature-slug>`. Push the feature branch and open/update a PR targeting `ezz-agent`.
6. Merge the feature PR into `ezz-agent` only after its required checks/reviews pass and repository policy permits it. This is a staging-only integration, not primary-branch promotion.
7. After staging changes are integrated, open/update a PR from `ezz-agent` to the primary branch. Keep it open; do not merge it without explicit user approval.
8. Report all branch names, PR targets, and commit SHAs.

## Divergence and conflicts

- Compare histories before updating or reconciling branches.
- If `ezz-agent` and the primary branch have diverged, preserve commits on both sides. Integrate the latest primary changes into the staging lane only with a non-destructive merge/rebase strategy consistent with repository policy. Never rewrite a shared remote branch.
- Prefer repository-native PR conflict resolution where possible.
- If conflicts require product or business decisions, do not guess. Explain the conflict and ask the smallest necessary question.
- If a branch is protected, follow its required PR/review process. Never bypass protection.

## Avoiding accidental primary-branch work

- Before committing, verify the current branch name and upstream.
- Before pushing, verify the exact remote and branch destination.
- Before creating a PR, verify its base branch. The staging feature PR base is `ezz-agent`; the promotion PR base is the repository's primary branch.
- Never use a vague command or script that might push the current branch to its default upstream without checking the destination.
- Never push a staging or feature branch to the primary branch's ref.
