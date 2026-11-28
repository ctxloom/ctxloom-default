---
description: Release workflow for versionator projects
tags:
  - versioning
  - release
  - workflow
content_hash: sha256:4fdaaeee53dcaad08f9b01667098ef2d6ce8e0226fb378c26e3c6c46ae7e6168
---
Release workflow for versionator 2. The user MUST specify a version or
a bump level. Never auto-select one.

User input: $ARGUMENTS
- Fixed version: "0.1.0", "1.0.0", "2.3.4"
- Bump level: "patch", "minor", "major"

If neither is given, STOP and ask the user. Do not guess, and do not
infer a level from the commits (that is `suggest-version`, which only
recommends).

Only cut a release on the user's explicit instruction. Agents never
release on their own initiative; ltk blocks release commands for that
reason.

What versionator treats as released
- The latest matching release tag is what is released. VERSION is the
  version being worked toward.
- `release` refuses a VERSION that is <= the latest tag.
- Check the state first with `versionator output version --format json`
  (the stamp and its parts: current version, latest release tag,
  commits since, on-tag/dirty, hash). Read the JSON; do not scrape the text output and do not use `git describe`.

Steps
1. Parse the user input into a version or a bump level.
2. Write VERSION:
   - bump level: `versionator bump patch|minor|major`
   - fixed version: `versionator set X.Y.Z`
   Both write only VERSION plus the configured file updates (Cargo.toml
   and the like). They never commit or amend, and never skip hooks.
3. Stage only what is meant to ship: the files bump/set wrote (VERSION
   plus the configured file updates) and the change being released,
   each by path. Never a blanket `git add -A` or `git add .`.
4. Commit with a conventional message (fix: / feat: / feat!:) using
   the normal hooks. Never `--amend`, never `--no-verify`. Fix hook
   failures and commit again.
5. Run `versionator release push` to create the tag and push it in one
   atomic step.

CRITICAL: always `versionator release push`. Never `versionator release`
alone, and never raw `git push origin <tag>` / `git push origin <branch>`.
- `release` alone only creates the local tag; it does not publish it.
  Splitting create and push lets local and remote drift, leaving an
  orphan tag that conflicts with later releases.
- `release push` is the single point at which a version becomes public.
  Automation that fires on a tag push (GitHub Releases, deploys,
  artifact builds) relies on the tag landing on origin from that one
  step.

If the local and remote tags disagree (a tag exists on one side only, or
points at different commits), STOP and ask the user. Do not reconcile
by force, delete tags, or retag.

If versionator exits non-zero, read the coded diagnostic in the
`--format json` output and report it. Do not work around it.

IMPORTANT: Never auto-select a version. The user must specify it.