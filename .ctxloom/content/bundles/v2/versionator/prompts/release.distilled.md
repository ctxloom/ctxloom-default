---
source_sha256: e9dfefdaf5f711d1150c3d04db2a922490c3d7e36f6164d48781e400dc2fc2b4
---
# release

Release workflow for versionator 2. User MUST specify a version or bump level. Never auto-select; STOP and ask if absent. Release only on explicit user instruction (ltk blocks agent-initiated releases).

User input: $ARGUMENTS
- Fixed: X.Y.Z
- Bump: "patch" | "minor" | "major"

State: latest release tag = released; VERSION = being worked toward. `release` refuses VERSION <= latest tag. Read state with `versionator output version --format json` (never `git describe`, never scrape text).

Steps:
1. Parse version or bump level
2. `versionator bump patch|minor|major` or `versionator set X.Y.Z` — writes VERSION + configured file updates only; never commits/amends
3. Stage only what ships, by path: files bump/set wrote + the change being released. Never `git add -A`/`git add .`
4. Commit with conventional message (fix:/feat:/feat!:), normal hooks. Never `--amend`, never `--no-verify`
5. `versionator release push` — creates tag and pushes atomically

CRITICAL — ALWAYS `versionator release push`. Never:
- `versionator release` alone (local tag only; drift, orphan tags)
- Raw `git push origin <tag>` or `<branch>`

`release push` = the single point a version becomes public; tag-triggered automation depends on it.

Local and remote tags disagree → STOP and ask the user. No force, no tag deletion, no retag.

Non-zero exit → read the coded diagnostic in `--format json`, report it, don't work around it.

RULE: Never auto-select version.
