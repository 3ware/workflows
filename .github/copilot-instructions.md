# Reusable Workflows

This repository publishes reusable GitHub Actions workflows and composite actions for repositories across the 3ware organisation. Changes to their interfaces or behaviour can affect many callers, so preserve compatibility, use least-privilege permissions, and keep the consumer documentation accurate.

## Tech stack

- GitHub Actions reusable workflows, declared with `workflow_call`.
- GitHub Actions composite actions.
- Trunk Code Quality for repository checks.
- release-please (`simple` release type) for versioning and changelog generation.
- Renovate for dependency updates.
- `gh actions-lock` for managing the actions lockfile.

## Guidelines

- Treat a change as breaking when an existing caller must change to remain compatible. Examples include adding a required input or secret, renaming or removing an input or output, changing output meaning, or changing required permissions.
- Breaking changes require a major version bump. Keep major-version bumps review-required: reviews in this repository check the workflow or action, not every repository that calls it. Do not assume caller compatibility or approve a breaking change automatically.
- Preserve compatibility for existing callers where possible. Prefer optional inputs with safe defaults when adding configuration.
- Keep permissions to the minimum required. Declare workflow permissions explicitly and grant additional permissions only to the jobs that need them.
- Keep workflow inputs, secrets, outputs, permissions, and usage examples in `.github/README.md` aligned with the implementation.
- Pin third-party actions to explicit versions and keep `.github/workflows/actions.lock` up to date using the repository's action-lock process.
- Use conventional pull request titles. They become the squashed commit message and are used by release-please to determine release notes and version bumps.
- Follow `.editorconfig` and keep changes focused on the requested workflow or action.
- Use British English spelling and grammar.

### Code Ownership

- CODEOWNERS assigns `@3ware/repo-maintainers` by default, with explicit exceptions for paths without a designated owner.
- Keep the paths without a designated code owner in CODEOWNERS and the PR Check `path-filters` list in sync.

### Linting and Formatting

- Run `trunk check` to validate changes. Use `trunk fmt` to apply configured formatting when needed. The trunk executable is at `.trunk/tools/trunk` if it is not on `PATH`.
- Keep repo-specific linter configs in `.trunk/configs/`, rather than the repository root.
- For linters shared by Trunk and CodeRabbit, keep CodeRabbit’s tool disabled where Trunk owns the corresponding check.

### Maintenance

- Ensure each reusable workflow (file name prefixed with `reusable-`) and composite action has a package rule in .github/renovate.json5 that overrides the preset’s labels and commitMessagePrefix.

## Project structure

- `.github/workflows/reusable-*.yaml`: reusable workflows published for callers.
- `.github/actions/`: composite actions published for callers.
- `.github/workflows/`: repository automation, including checks, release, and dependency maintenance.
- `.github/legacy/`: legacy workflows.
- `.github/README.md`: consumer documentation and examples for reusable workflows and composite actions.
- `.github/release-please-config.json`, `.github/release-please-manifest.json`, and `CHANGELOG.md`: release configuration and history.
- `.github/workflows/actions.lock` and `.github/gh-actions-lock.version`: action lock data and tool version.

## Resources

- The [GitHub Actions documentation](https://docs.github.com/en/actions) covers reusable workflows and composite actions.
- Use `.github/README.md` as the source for how callers consume the published workflows and actions.
- `trunk check` and `trunk fmt` lint and format changed files.
- Use `gh actions-lock` to update the actions lockfile when action references change.
