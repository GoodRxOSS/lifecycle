---
id: workspace-gateway
name: Workspace gateway
paths:
  - "sysops/workspace-gateway/**"
---

- The gateway is plain Node.js ES modules tested with `node --test`; it does not use the app's TypeScript build or Jest.
- Every request is authenticated before it reaches a workspace operation or the preview proxy. Flag new routes that skip `auth.mjs`.
- The preview proxy forwards only to the workspace it belongs to; flag any path where the target host or port comes from the request without validation.
- Commands run inside a workspace take arguments as arrays, never as an interpolated shell string.
- CI enforces coverage thresholds for this directory (`test:coverage:gateway`); new behavior comes with tests in a matching `*.test.mjs` file.
