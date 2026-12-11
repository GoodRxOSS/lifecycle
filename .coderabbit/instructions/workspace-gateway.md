---
id: workspace-gateway
name: Workspace gateway
paths:
  - "sysops/workspace-gateway/**"
---

- The gateway is plain Node.js ES modules tested with `node --test`; it does not use the app's TypeScript build or Jest.
- Every request is authenticated before it reaches a workspace operation or the preview proxy. Flag new routes that skip `auth.mjs`.
- The preview proxy forwards only to the workspace it belongs to; flag any path where the target host or port comes from the request without validation.
- The gateway's own process calls (git, ss, ps) pass arguments as arrays to `execFile`, never as an interpolated shell string.
- The shell command tools run the caller's command string with `bash -lc` by design; do not flag that string itself. Flag gateway-built values (paths, refs, ports) concatenated into it.
- CI enforces coverage thresholds for this directory (`test:coverage:gateway`); new behavior comes with tests in a matching `*.test.mjs` file.
