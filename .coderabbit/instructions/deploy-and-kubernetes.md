---
id: deploy-and-kubernetes
name: Builds, Helm and Kubernetes
paths:
  - "src/server/lib/nativeHelm/**"
  - "src/server/lib/nativeBuild/**"
  - "src/server/lib/helm/**"
  - "src/server/lib/kubernetes/**"
  - "src/server/lib/kubernetes.ts"
  - "src/server/lib/kubernetesApply/**"
  - "src/server/lib/codefresh/**"
  - "src/server/lib/deploymentManager/**"
  - "src/server/lib/shell.ts"
  - "helm/**"
  - "sysops/dockerfiles/**"
  - "*.Dockerfile"
  - "Dockerfile"
exclude:
  - "**/*.test.ts"
  - "**/__tests__/**"
---

- Values that come from pull requests or lifecycle.yaml (branch names, service names, environment variables, Helm values, build arguments) are untrusted. They are quoted or escaped before they reach a shell command, a Helm `--set` value or a manifest, including `$` and newline characters.
- Helm value merging follows a fixed precedence: defaults, then chart configuration, then service configuration. Flag changes that alter which layer wins.
- Generated Kubernetes objects carry the labels and annotations that teardown and cleanup rely on, and stay inside the environment's namespace.
- Jobs and pods that build or deploy set resource requests, a deadline or TTL, and survive cluster-autoscaler eviction where the existing jobs do.
- Docker images pin base image and tool versions in line with `.mise.toml` and `package.json` (`packageManager`).
- Changes here affect every repository Lifecycle deploys; ask for tests that cover the exact command or manifest produced.
