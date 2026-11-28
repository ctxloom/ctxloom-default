---
description: Determine appropriate version bump
tags:
  - versioning
  - semver
content_hash: sha256:6cd3ad089f988c52e402e9f8b5dec8d7b9e0c45faab38d20bf71470b915de931
---
Analyze these changes and recommend the appropriate semantic version bump:

Current version: {{version}}

Changes:
{{changes}}

Take the current version and the commits since the latest release tag
from `versionator output version --format json`, not from `git describe`.

Consider:
- Are there breaking API changes? → major
- New backward-compatible features? → minor
- Bug fixes only? → patch
- Is this pre-1.0? Different rules apply

Recommend version and explain reasoning.

This prompt only recommends; it does not execute the bump. When the
user wants to actually cut the release, hand off to the `release`
prompt: `versionator bump` or `set` (which write VERSION only), a
normal conventional commit, then `versionator release push` (NOT bare
`versionator release`, and NOT a raw `git push` of the tag).