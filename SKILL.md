---
name: version-release-workflow
description: Apply a reusable versioning, changelog, release preparation, commit, and git tag workflow. Use when Codex needs to decide SemVer bumps, update CHANGELOG or release notes, synchronize version files such as Cargo.toml/package.json/pyproject.toml, prepare or review a release commit, create version tags, or add project-specific release rules to AGENTS.md.
---

# Version Release Workflow

## Overview

Use this skill to handle version-control-adjacent release work consistently while still respecting each repository's own rules. Prefer project instructions such as `AGENTS.md`, existing release scripts, and existing changelog style over these defaults whenever they conflict.

## Workflow

1. Inspect repository context before editing:
   - Read `AGENTS.md` or equivalent agent instructions.
   - Find version files: `Cargo.toml`, `package.json`, `pyproject.toml`, `setup.cfg`, `.csproj`, `pom.xml`, `gradle.properties`, or existing app constants.
   - Find release-history files: `CHANGELOG.md`, `RELEASES.md`, `docs/progress.md`, GitHub release notes, or project-specific docs.
   - Check existing tags with `git tag --list` and recent history with `git log --oneline --decorate -n 20` when release context matters.

2. Classify the change before proposing a version:
   - `MAJOR`: breaking workflow changes, incompatible output/API behavior, data migration requirements, removed user-facing capabilities, or changed public contracts.
   - `MINOR`: compatible user-facing features, new settings, new supported formats or metadata types, new commands, or additive public behavior.
   - `PATCH`: bug fixes, documentation-only changes, internal cleanup, test-only changes, packaging fixes, or behavior-preserving maintenance.
   - `No bump`: work that is not being released yet, exploratory changes, or updates explicitly kept under `Unreleased`.

3. Ask before changing version numbers when project rules require confirmation:
   - State the current version, proposed next version, and reason.
   - Wait for user confirmation before editing version files or creating tags if the repository requires it.
   - If project rules are silent and the user explicitly asked to release or bump, proceed with a conservative SemVer choice and report the rationale.

4. Update release history:
   - Prefer `CHANGELOG.md` for version-oriented history.
   - Keep an `Unreleased` section for pending work when the file already uses it, or add one if appropriate.
   - Move relevant unreleased entries into a dated version section when preparing a release.
   - Keep entries concise and user-facing. Avoid copying detailed implementation notes unless they affect behavior or operation.
   - Use milestone docs such as `docs/progress.md` for broader project history and verification summaries; do not duplicate full changelog content there.

5. Synchronize version files:
   - Update all authoritative version sources used by the project.
   - For Cargo projects, update `Cargo.toml` and let Cargo update `Cargo.lock` when applicable.
   - For Node projects, update `package.json` and lockfiles using the repo's package manager when appropriate.
   - For Python projects, update the configured project version source and any generated lock metadata only through the project's normal tooling when possible.
   - Check app UI constants, installer metadata, build scripts, and plugin manifests if they carry duplicated version strings.

6. Verify before committing or tagging:
   - Run the repo's required format, test, and build commands when practical.
   - If full verification is too expensive or unavailable, run the highest-signal subset and state exactly what was not run.
   - Inspect `git diff` and `git status --short` before staging.

7. Commit and tag:
   - Keep version bump, changelog update, lockfile update, and directly related release metadata in the same commit unless project rules say otherwise.
   - Use a clear commit message such as `Bump version to X.Y.Z` or the repository's existing release-message style.
   - Create a matching annotated or lightweight tag according to existing project practice, typically `vX.Y.Z`.
   - Do not push unless the user explicitly asks.

## Changelog Style

Use the existing format if present. When creating a new changelog, use this compact shape:

```markdown
# Changelog

This file keeps a concise version-oriented history. Detailed implementation notes belong in project docs or commit history.

## [Unreleased]

- No unreleased changes recorded yet.

## [X.Y.Z] - YYYY-MM-DD

- Added ...
- Changed ...
- Fixed ...
```

Do not invent historical version mappings that cannot be supported by tags, commits, or existing documentation. If history exists but versions are unclear, group it as early development or pre-release history and say what evidence was used.

## Project Rules

When a repository has no release workflow, add concise project-specific guidance to `AGENTS.md` rather than overloading the changelog. Useful durable rules include:

- Which file owns version history.
- Which file owns milestone/progress history.
- Which version files must be kept in sync.
- Whether user confirmation is required before version bumps.
- Required verification commands before release commits.
- Tag naming convention.

Keep reusable policy in this skill; keep repository-specific paths and commands in the repository.