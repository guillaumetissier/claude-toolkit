# Changelog

## [Unreleased]

### Added
- `common` plugin: `semver-changelog` and `doc-style` skills, `doc-writer` subagent, shared across project types.
- `php` plugin (depends on `common`): `/php:dev` workflow, `conventions` and `unit-test` skills, `phpunit-writer` and `reviewer` subagents.
- README: versioning policy (one version for the whole repository).
- `common` plugin: `git-workflow` skill (branches, CHANGELOG, review, merge, branch cleanup, tag).
