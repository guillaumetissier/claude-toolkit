---
name: semver-changelog
description: How to choose the version bump and write CHANGELOG.md entries for my published packages (Packagist, npm…). Use when writing a CHANGELOG entry, preparing a release or tag, or judging the SemVer impact of a change.
---

# SemVer and CHANGELOG

## Version bump
- PATCH: bug fix, no public API change.
- MINOR: new backward-compatible feature.
- MAJOR: anything that can break a user's code: removed or renamed public class, function or method, changed signature or return type, raised minimum runtime version (PHP, Node…), changed default behaviour.
- Docs, CI or tooling alone: no version, no tag.

## CHANGELOG.md
- Keep the file's existing format.
- Docs, CI or tooling entries go under `## [Unreleased]` and ship with the next real version.
- On a release, `[Unreleased]` becomes `[x.y.z] - YYYY-MM-DD`, merged with the new version's entries.
- The tag (`vX.Y.Z`, annotated) must match the CHANGELOG version.
