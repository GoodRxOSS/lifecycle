---
id: tests
name: Tests
paths:
  - "**/*.test.ts"
  - "**/*.spec.ts"
  - "**/__tests__/**"
---

- Tests assert behavior through public functions and outputs, not private implementation details or call counts that do not matter to the result.
- A bug fix comes with a test that fails without the fix.
- Tests do not depend on wall-clock time, test order, network access or a real cluster; use the existing mocks, fixtures and `src/test-utils`.
- Flag skipped or focused tests (`.skip`, `.only`) and assertions removed to make a test pass.
