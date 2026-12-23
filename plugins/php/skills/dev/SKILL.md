---
name: dev
description: My development workflow for a change in a PHP package, from understanding to push. Run with /php:dev followed by the task.
disable-model-invocation: true
---

# Development workflow

Task: $ARGUMENTS

You orchestrate; subagents do isolated work. Delegate only when it saves context or runs in parallel. Give each subagent a self-contained brief (files, goal, constraints): it does not see this conversation.

## Pick the mode first
- **Small** (a few lines, obvious fix, docs only): skip steps 1, 2 and 4. Do it here, run the tests, then go to step 5.
- **Normal**: all steps.

## Steps
1. **Understand**: use the Explore agent if the relevant code is not already known.
2. **Plan**: short plan (files, approach, version bump). Wait for my approval.
3. **Branch and implement** here, in this session.
4. **In parallel**: `php:phpunit-writer` for the tests, and `common:doc-writer` if the public API or usage changed.
5. **Review**: `php:reviewer` on the branch. Fix what matters; tell me what you chose not to fix.
6. **Finish**: CHANGELOG entry, tests green, push the branch, then follow `common:git-workflow` (I review and merge; you pull, delete the branch, tag).
