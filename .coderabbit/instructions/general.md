---
id: general
name: General
paths:
  - "src/**"
  - "sysops/**"
  - "scripts/**"
---

- New TypeScript and JavaScript source files start with the Apache 2.0 license header used across the repository.
- Prefer the smallest change that solves the problem. Flag new abstractions, options or configuration that the pull request does not need.
- Flag unrelated refactors, formatting churn and edits to code outside the change's purpose.
- Import from the existing path aliases and shared helpers (for example `src/shared/utils.ts` and `src/server/lib/*`) instead of adding near-duplicates.
- Errors that reach API clients use the existing error helpers and response shapes; they never include stack traces, credentials or internal hostnames.
- Logging uses the shared logger; log lines must not include secrets, tokens or full request bodies.
