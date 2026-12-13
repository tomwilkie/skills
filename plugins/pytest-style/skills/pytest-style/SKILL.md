---
name: pytest-style
description: How to write pytest tests that stay small and trustworthy, covering mocking boundaries, test structure, fixtures and parametrization. Use when writing, reviewing or refactoring Python tests, adding coverage, or working in tests directories and conftest.py.
paths:
  - "tests/**"
  - "**/test_*.py"
  - "**/*_test.py"
  - "**/conftest.py"
---

# pytest style

Practices for pytest tests that no linter checks. Each rule has a bad example, a good example and
notes.

## What wins

The project's `CLAUDE.md`, its `tests/conftest.py` and its existing tests take precedence over
these rules. Where a rule's example differs from the repo, follow the repo. For example, a repo
without pytest-mock has no `mocker` fixture, so use `unittest.mock.patch` instead.

Before adding a test, read the "What a test is for" rules in the project's `CLAUDE.md`, if it has
them. They decide whether a test is needed at all. The rules here decide how to write it.

## Rules

### Mocking

| Rule | Description |
| --- | --- |
| [mock-boundaries](rules/mock-boundaries.md) | Mock external boundaries, not internal logic |
| [mock-autospec](rules/mock-autospec.md) | Use `autospec` to keep mocks faithful to real signatures |

### Test structure

| Rule | Description |
| --- | --- |
| [struct-test-naming](rules/struct-test-naming.md) | Name tests after the behaviour they verify |
| [struct-one-behavior](rules/struct-one-behavior.md) | Test one behaviour per test |
| [struct-no-logic](rules/struct-no-logic.md) | Keep conditionals and loops out of tests |

### Fixtures

| Rule | Description |
| --- | --- |
| [fixture-scope](rules/fixture-scope.md) | Use the narrowest fixture scope that works |
| [fixture-factory](rules/fixture-factory.md) | Use factory fixtures for varied test data |

### Parametrization

| Rule | Description |
| --- | --- |
| [param-parametrize](rules/param-parametrize.md) | Replace duplicated tests with `parametrize` |
| [param-ids](rules/param-ids.md) | Give parametrized cases readable ids |

## Where the rules come from

The files in `rules/` are copied unchanged from the testing skill in
[ludo-technologies/python-best-practices](https://github.com/ludo-technologies/python-best-practices/tree/fa0d3f58afb8bf56c028bb559e0e7bc1538e079a/skills/testing),
copyright 2026 Ludo Technologies LLC, under the MIT licence in this plugin's `LICENSE`. This
plugin uses nine of its twelve rules. It leaves out `fixture-conftest`, `mock-monkeypatch` and
`struct-aaa-pattern`.
