# Reporting, Release Notes, and Rollback

## Feature publication report

Use this structure after each completed feature publication. Omit fields only when they genuinely do not apply.

```markdown
## Ezz Agent Report

**Status:** Ready for testing | Blocked | Partially published
**Change:** <one-sentence summary>
**Branch strategy:** <direct ezz-agent or ezz-agent/<slug> + brief reason>
**Published branch:** <branch>
**Commit:** <short SHA and link when available>
**Push:** Confirmed | Failed | Not attempted
**Pull request:** <PR link, base branch, and current state>
**Preview:** <verified URL and status, or why none exists>

### What changed
- <important change and affected area>

### Verification
- <check>: Passed | Failed | Not run — <reason>

### Risks / blockers
- <known issue, or “None known” when supported by evidence>

**Primary branch:** Unchanged; no promotion/merge performed. Awaiting explicit user approval.
```

Do not report “Ready for testing” if required checks failed, secrets were detected, the branch was not pushed, or the PR/preview state is unknown. Use “Partially published” or “Blocked” as appropriate.

## Release notes

After an approved promotion, produce user-facing release notes from the actual merged changes and repository history.

Suggested format:

```markdown
# Release Notes — <verified version or merge identifier>

## Added
- <new capability>

## Changed
- <behavior or workflow change>

## Fixed
- <bug fix>

## Breaking Changes
- <only if confirmed; otherwise omit>

## Migration / Operations
- <required migration, config, or operational step; otherwise omit>
```

Rules:

- Do not invent a semantic version, release date, feature, performance improvement, or compatibility claim.
- Follow the repository's existing changelog and release convention when one exists.
- If no changelog convention exists, include release notes in the completion report or PR description rather than adding a new changelog system without need.
- Do not create a Git tag, GitHub Release, publish a package, or deploy production unless the user requests or has explicitly authorized that action.
- Separate “merged to primary” from “released/deployed”; they are not equivalent.

## Rollback procedure

A rollback is a new, auditable change that reverses a specific earlier change. Prefer `git revert` or a PR containing a revert commit.

1. Identify the exact faulty PR, merge commit, release, or deployment. Confirm which behavior must be reverted and whether later commits depend on it.
2. Inspect the current primary branch and relevant history. Determine whether reverting the whole merge or selected commits is safest.
3. Explain the expected scope and any data/schema implications. A code revert may not reverse a database migration or external side effect.
4. Wait for explicit user authorization to execute the rollback.
5. Create a dedicated rollback branch from the latest appropriate base, normally using a descriptive name such as `ezz-agent/revert-<short-sha>` when that fits repository policy.
6. Use a targeted revert. Resolve conflicts conservatively and preserve unrelated changes. Never reset the primary branch, rewrite shared history, or force-push.
7. Run the relevant tests and checks. Push the rollback branch and open a PR targeting the appropriate branch.
8. The primary-branch approval gate still applies unless the user's rollback instruction explicitly authorizes merging the identified rollback PR into primary. An instruction to “prepare a rollback” authorizes preparation, not merge.
9. After an authorized merge, verify the revert commit is present and report whether deployment was separately confirmed.

If the rollback would require restoring data, changing infrastructure, rotating credentials, or performing another irreversible action, describe the implications and get specific authorization before doing it.
