---
id: api-routes
name: API routes
paths:
  - "src/app/api/**"
  - "src/pages/api/**"
  - "src/server/lib/createApiHandler.ts"
  - "src/server/lib/v2RoutePolicyManifest.ts"
  - "src/server/lib/apiTokenScopes.ts"
  - "src/server/lib/roles.ts"
exclude:
  - "**/*.test.ts"
---

- Every exported `/api/v2` method is wrapped with `createApiHandler`, `createPrincipalApiHandler` or `createPublicApiHandler`, and has a matching entry in `src/server/lib/v2RoutePolicyManifest.ts`. Flag a mismatch between the handler's auth options and its manifest entry.
- A new public route, a removed role check or a wider API key scope needs a stated reason in the pull request.
- Each handler keeps its `@openapi` block in step with the real request and response: status codes, error codes and schema references.
- Request input is validated before use. Repository, environment and site identifiers from the request are checked against what the caller is allowed to access, not only that they exist.
- Changing or removing a field in an existing response is a breaking change for API clients; call it out.
