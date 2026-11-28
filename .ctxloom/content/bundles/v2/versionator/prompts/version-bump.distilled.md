---
source_sha256: f3df248ad809d14b6bdc9041afdee9ba883bcbe6122a1b7a7916176d56a0b81c
---
# version-bump

Analyze changes and recommend semantic version bump.

Current version: {{version}}
Changes: {{changes}}

Take current version and commits since the latest release tag from `versionator output version --format json`, not `git describe`.

Decision rules:
- Breaking API changes → major
- New backward-compatible features → minor
- Bug fixes → patch
- Pre-1.0 applies different rules

Output: Recommended version + reasoning.

Recommendation only. To release, hand off to the `release` prompt: `versionator bump`/`set` (VERSION only), normal conventional commit, then `versionator release push` (NOT bare `versionator release`, NOT raw `git push` of the tag).
