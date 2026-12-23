---
name: unit-test
description: PHPUnit test conventions for my PHP packages. Use when writing, updating or reviewing PHPUnit tests.
---

# PHPUnit conventions

- No unit tests for Repository and Controller classes (if the package has any).
- One test class per class: `src/Foo/Bar.php` → `tests/Foo/BarTest.php`. `tests/` mirrors the `src/` tree exactly.
- Naming: `test<FunctionName>`, followed by its `#[DataProvider]` named `data<FunctionName>`.
- Always test edge cases and failures (invalid input, empty values, boundaries, expected exceptions), not just the happy path. The data provider carries the cases, each with a descriptive key.
- Run tests with the project's own command (`composer test` if defined in `composer.json`, else `vendor/bin/phpunit`).
- Follow the style of the existing tests in the project (attributes, assertion style, folder layout).
