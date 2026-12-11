---
id: public-repo-hygiene
name: No private references
mode: warning
---

This repository is public.

Fail when the pull request title, description, commit messages or changed files contain references that only make sense inside a private organization: issue keys or links from a private tracker (for example `[ABC-123]` or `*.atlassian.net` links), links to private chat workspaces, internal hostnames or URLs, cloud account IDs, or real secrets and tokens.

Pass otherwise. Placeholder values such as `example.com`, `ABC-123` in documentation, or obviously fake tokens in tests do not count.
