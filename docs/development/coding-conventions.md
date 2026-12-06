# Coding conventions

## Rust

- Write minimal, readable Rust without speculative abstractions. Use pattern matching, iterators, and immutable state when clearer.
- Keep methods and types focused; follow existing module and re-export patterns.
- Surface failures explicitly. Do not swallow errors or return success for invalid input.

## Configuration and contracts

- Preserve public types, config keys, defaults, and serialized data formats (including layout CSVs) unless a change is explicitly approved.
- Trace mode changes from YAML deserialization and validation through dispatch and output.
- Check [placement rules](../placement-rules.md) across generation, mutation, and seed repair, and [scoring](../evaluation/scoring.md) across evaluator metrics, penalties, fitness, and CSV output.

## Validation

- Use the smallest existing test target that covers the change. Test intentional behavior and nontrivial edge cases, not language or library behavior.
- Use `.\scripts\test.ps1` for offline workspace doc and target tests.
- Use the repository's rustfmt and Clippy settings. Run `.\scripts\lint.ps1` only when auto-fixes are appropriate; review lint and test diffs for unrelated edits.
- Link to existing formulas and config references instead of duplicating them.
