# Version Release Workflow Skill

Reusable Codex skill for SemVer decisions, changelog maintenance, release preparation, and git version tags.

## Install

Clone or place this repository in your Codex skills directory, using `version-release-workflow` as the skill folder name. Restart Codex if the skill list does not refresh automatically.

## Usage

```text
Use $version-release-workflow to decide whether this change needs a version bump and update the changelog.
```

```text
Use $version-release-workflow to prepare a release commit and tag for this repo.
```

## Files

- `SKILL.md`: Codex skill instructions.
- `agents/openai.yaml`: Codex UI metadata.

Repository-specific release rules should live in each project's `AGENTS.md` or equivalent guide.