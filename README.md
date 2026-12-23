# claude-toolkit

Claude Code plugins (skills and subagents), one plugin per project type, installed per project.

## Plugins

| Plugin | Content |
|---|---|
| `common` | Shared by every plugin: skills `git-workflow`, `semver-changelog`, `doc-style` · subagent `doc-writer` |
| `php` | `/php:dev` workflow · skills `conventions`, `unit-test` · subagents `phpunit-writer`, `reviewer` · installs `common` automatically |

## Install

Add the marketplace once:

```
/plugin marketplace add guillaumetissier/claude-toolkit
```

Then, inside a project, enable the plugin for that project only:

```
/plugin install php@claude-toolkit --scope project
```

## Usage

```
/php:dev Add a toArray() method to the Foo class
```

## Validate

```
claude plugin validate . --strict
claude plugin validate plugins/php --strict
```

## Versioning

One version for the whole repository, following [SemVer](https://semver.org/).

On each release, use the same number in:
- `version` of every `plugins/*/.claude-plugin/plugin.json`, even for a plugin that did not change;
- the `CHANGELOG.md` section `[x.y.z] - YYYY-MM-DD`;
- the annotated tag `vX.Y.Z`.

| Change | Bump |
|---|---|
| Rename or remove a skill or subagent, or change what it expects | MAJOR |
| Add a skill, subagent or rule | MINOR |
| Reword or fix an existing rule | PATCH |
| README, CI or tooling only | none: entry under `[Unreleased]` |

While in `0.x`, breaking changes may still happen in MINOR versions.
