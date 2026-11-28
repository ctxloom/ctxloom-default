---
description: Display current version and suggest next version based on changes
tags:
  - versioning
  - semver
  - analysis
content_hash: sha256:9ed0fb2c754b65b6835cafc4360eef9885061c5f73f582b154f8c158a5e39265
---
Analyze the repository and suggest the next semantic version.

Steps:
1. Get the current state from versionator's JSON output, not from
   `git describe`:
   `versionator output version --format json`
   Read the current version (VERSION, the version being worked toward),
   the latest release tag (what is released), the commits since that
   tag, and whether HEAD is on-tag and dirty. Release tags are
   `<scope><prefix><strict semver>` and are found by versionator, which
   counts first-parent; `git describe --tags` does not find them
   reliably.
2. If VERSION is <= the latest tag while HEAD is past it, versionator
   reports the tag's next patch as the effective version, with a
   warning. Report that warning; suggest from the tag, not VERSION.
3. Analyze the commit messages and code changes since the latest tag.

Display format:
```
Current version: X.Y.Z
Latest release tag: vX.Y.Z
Commits since last release: N

Changes:
- [list key changes]

Suggested next version: X.Y.Z
Reasoning: [explanation based on semver]
```

Semver rules:
- MAJOR (X): Breaking API changes, incompatible modifications
- MINOR (Y): New backward-compatible features, significant enhancements
- PATCH (Z): Bug fixes, minor improvements, documentation

Pre-1.0 rules:
- Breaking changes can be MINOR (0.X.0)
- Features can be PATCH (0.0.X)

Be conservative: when uncertain, suggest the lower bump level.

This prompt only suggests; it does not execute. When the user asks to
actually cut the release, hand off to the `release` prompt, which
mandates `versionator release push` (NOT bare `versionator release`,
and NOT a raw `git push` of the tag).