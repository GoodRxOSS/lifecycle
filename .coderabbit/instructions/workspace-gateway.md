---
id: workspace-gateway
name: Workspace gateway
paths:
  - "sysops/workspace-gateway/**"
---

- The gateway is plain Node.js ES modules tested with `node --test`; it does not use the app's TypeScript build or Jest.
- Every request is authenticated before it reaches a workspace operation or the preview proxy. Flag new routes that skip `auth.mjs`.
- The preview proxy forwards only to the workspace it belongs to; flag any path where the target host or port comes from the request without validation.
- Process calls use `execFile` with an argument array where possible. When the gateway builds a command string for `bash -lc`, every value it inserts (paths, refs, messages, ports) is quoted with `quoteShellSingle`; flag values inserted without it. The shell command tools run the caller's own command string with `bash -lc` by design; that string is not a defect.
- CI enforces coverage thresholds for this directory (`test:coverage:gateway`); new behavior comes with tests in a matching `*.test.mjs` file.
