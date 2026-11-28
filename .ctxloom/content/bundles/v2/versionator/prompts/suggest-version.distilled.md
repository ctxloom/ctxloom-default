---
source_sha256: 43c072666b0f6e59e728fa5ed934664575974bc8a08647a6af37f988a99b0ee1
---
# suggest-version

Analyze repo and suggest next semantic version.

Steps:
1. State from `versionator output version --format json` (not `git describe`): current version (VERSION), latest release tag, commits since, on-tag/dirty
2. If VERSION <= latest tag while HEAD is past it, versionator reports the tag's next patch with a warning; relay the warning, suggest from the tag
3. Analyze commit messages and code changes since the latest tag

Output:
```
Current version: X.Y.Z
Latest release tag: vX.Y.Z
Commits since last release: N

Changes:
- [key changes list]

Suggested next version: X.Y.Z
Reasoning: [semver justification]
```

Semver:
- MAJOR (X): Breaking API changes
- MINOR (Y): New backward-compatible features
- PATCH (Z): Bug fixes, minor improvements

Pre-1.0: Breaking changes → MINOR (0.X.0), features → PATCH (0.0.X)

**BE CONSERVATIVE** — uncertain cases use lower bump.

**HAND OFF to `release` prompt** for execution (mandates `versionator release push`, never bare `versionator release` or raw `git push`).
