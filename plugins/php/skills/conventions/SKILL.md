---
name: conventions
description: Coding conventions for my PHP packages (design, typing, public API, tooling). Use when writing, refactoring or reviewing PHP code.
---

# PHP conventions

These are libraries published on Packagist: anything public is a compatibility promise to users.

## Design
- Keep Symfony's architecture conventions: directory structure, class naming and suffixes (`*Controller`, `*Repository`, `*Subscriber`…), services wired through dependency injection.
- One class per file.
- SOLID, pragmatically:
  - No interface for a single implementation: inject the concrete class, extract an interface when a second implementation appears. Exception: an extension point meant for users to replace (logger, cache, strategy…) gets an interface.
  - Single responsibility means one reason to change, not one public method: keep cohesive methods together, don't split into micro-classes.
- Composition over inheritance, constructor injection, no hidden static state.
- Classes `final` by default; open to inheritance only on purpose.

## Code
- `declare(strict_types=1);` and full native types on parameters, returns and properties.
- Minimal public API: `private` by default, `@internal` for public code not meant for users.
- Package-specific exceptions (common interface or base class), never a bare `\Exception`.
- PHPDoc only when native types can't express it (e.g. `array<string, Foo>`), never repeating the signature.
- Stay within the PHP minimum version from `composer.json`.
- No new Composer dependency without asking me.

## Tooling
- Follow the project's PHP-CS-Fixer and PHPStan config (`.php-cs-fixer.dist.php`, `phpstan.neon`, its level). Run both before saying the work is done.
