# Testing Rules

- Hard cap: Write at most 3–5 tests per new or modified file unless I explicitly ask for more, prioritizing critical paths and likely edge cases.
- What to test: Cover one happy path and the critical failure modes (invalid input, auth/permission errors, or external failures) at the public interface.
- What not to test: Do not write tests for framework/library behavior, type definitions, getters/setters, pass-through wrappers, or private helpers.
- No duplicate cases: Use parameterized/table-driven tests when checking multiple inputs for the same behavior instead of writing separate test functions.
