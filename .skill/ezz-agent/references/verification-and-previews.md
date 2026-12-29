# Verification and Preview Environments

## Project-aware verification

Build a verification plan from the actual repository rather than assuming a universal stack.

Inspect relevant files, for example:

- JavaScript/TypeScript: `package.json`, lockfiles, workspace configuration, `tsconfig*.json`, test and lint configuration.
- Python: `pyproject.toml`, `pytest.ini`, requirements files, `tox.ini`, and project tooling configuration.
- Rust: `Cargo.toml` and `Cargo.lock`.
- Go: `go.mod`, `go.sum`, and `Makefile`.
- .NET: solution/project files and build configuration.
- Java/Kotlin: Gradle or Maven files and wrapper scripts.
- Mobile, game, data, infrastructure, or monorepo projects: inspect their actual build/test entry points and CI workflows.

Also inspect `AGENTS.md`, README files, CI workflow definitions, existing scripts, and contributor documentation. Prefer the package manager indicated by the repository's lockfile and documented workflow.

## Quality gate checklist

Run applicable checks in this order, adjusting for the project:

1. **Scope and diff:** confirm only intended files changed; check whitespace and conflict markers; inspect generated files and lockfile updates.
2. **Focused tests:** run tests for changed modules or features.
3. **Static checks:** run the configured linter, formatter check, type checker, compiler, or static analysis tools.
4. **Build:** run the established build command for affected packages/targets.
5. **Broader tests:** run the full relevant suite when practical.
6. **Compatibility:** consider supported runtimes, browsers, operating systems, public APIs, database schemas/migrations, configuration, environment variables, and dependency constraints.
7. **Security hygiene:** inspect the outgoing diff for secrets, credentials, local config, unsafe debug artifacts, or accidentally committed data.
8. **CI/PR checks:** inspect all required status checks and review requirements before any staging or primary merge.

Do not invent test commands. Read package scripts and project documentation first. Avoid unnecessary dependency installation or running unfamiliar lifecycle scripts without inspecting them. If a check is not available or cannot run because of missing credentials/services, mark it **not run** and explain why.

## Handling failures

- Fix failures caused by the current change when the fix is within scope and safe.
- Distinguish pre-existing failures from regressions when baseline evidence is available.
- Do not hide flaky or environment-dependent failures. Record the exact command/check and useful failure summary without leaking secrets.
- If a blocking check fails, do not call the feature ready. A draft PR may still be published for visibility if publication is safe; label it blocked/not ready and include the failed check.
- If a secret or destructive migration risk is found, stop publication until resolved.

## Preview deployments

Preview environments are optional and depend on existing repository/provider configuration.

1. Inspect the PR checks, GitHub deployment/status records, CI output, and project deployment configuration.
2. Look for existing integration with providers such as Vercel or Cloudflare Pages, or another provider already used by the project. Configuration files are clues, not proof that a live preview was created.
3. Prefer the preview automatically generated for the feature PR or staging PR.
4. Confirm the deployment is tied to the expected branch/commit and is a preview URL, not the production domain.
5. Open or test the preview only through available, authorized tools. Report the exact URL and status only when confirmed.
6. If no preview exists, report “No preview deployment detected” and explain whether the provider is unsupported, unconfigured, or the deployment failed.

Do not add provider configuration, create or rotate secrets, alter domains, change production settings, or trigger a production deployment as a workaround. A manual preview deployment is allowed only when the repository already documents and authorizes that preview workflow and the command clearly targets a non-production preview environment.

## Before promotion

Immediately before merging a staging PR into the primary branch:

- Fetch the latest target branch and PR head.
- Confirm the PR head SHA still matches the commit the user approved.
- Confirm required CI checks and reviews are satisfied.
- Verify there are no unresolved merge conflicts.
- Re-run relevant tests against the final candidate or rely on authoritative, current CI checks when local execution is not possible.
- If new commits or conflict resolutions change the candidate after approval, pause and obtain fresh approval.

## After promotion

Verify the PR is merged, record the merge commit SHA, fetch the primary branch, and confirm the change is included. Run post-merge tests/build checks when feasible. Report any deployment status separately from Git merge status; a merged PR does not prove a production deployment succeeded.
