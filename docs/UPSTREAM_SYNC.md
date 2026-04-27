# Upstream sync runbook

This fork tracks [session-foundation/session-ios](https://github.com/session-foundation/session-ios). Stay current with upstream releases by running this runbook on a regular cadence (target: within 1 week of every upstream tag).

## Remotes

This repo has two remotes. Verify with `git remote -v`:

```
origin    https://github.com/crazyanonz/session-ios.git (fetch)
origin    https://github.com/crazyanonz/session-ios.git (push)
upstream  https://github.com/session-foundation/session-ios.git (fetch)
upstream  DISABLE (push)
```

Push to `upstream` is intentionally disabled to prevent accidents. We track `upstream/master` (releases), not `upstream/dev`.

## The runbook

```bash
# 1. Get latest upstream
git fetch upstream --tags

# 2. Fast-forward our master mirror
git checkout master
git merge --ff-only upstream/master
git push origin master

# 3. Create a sync branch off main
git checkout main
git pull --ff-only origin main
git checkout -b sync/upstream-$(date +%F)

# 4. Merge master into the sync branch
git merge master
# Resolve conflicts. Common hot spots:
#   - Session.xcodeproj/project.pbxproj (target list, file refs)
#   - SessionUIKit/Style Guide/Theme*.swift (theme registration)
#   - Session/Meta/Info.plist (bundle metadata)
#   - Localizable.strings (string keys)
# When in doubt, prefer upstream's structural change and re-apply the fork's
# value override on top. See ARCHITECTURE_FORK.md for what's fork-only.

# 5. Build + test before opening the PR
xcodebuild -project Session.xcodeproj -scheme Session \
  -destination 'platform=iOS Simulator,name=iPhone 16' build

# 6. Push and open PR sync/upstream-YYYY-MM-DD → main
git push -u origin sync/upstream-$(date +%F)
gh pr create --base main --title "sync: upstream $(git describe --tags --abbrev=0 upstream/master)" \
  --body "Merge upstream/master through tag X.Y.Z. Conflicts resolved: …"
```

## Conflict canary

`Session.xcodeproj/project.pbxproj` is the canary. If you see conflicts there on every sync, the rename strategy in Phase 3 needs tightening — file an issue and stop merging until resolved. The whole point of keeping target/scheme names as `Session` (not `PingPong`) is to avoid `.pbxproj` conflicts.

## What NOT to merge

- `upstream/dev` — unstable. Always sync from `upstream/master`.
- Trademark assets (Session logo/wordmark, Oxen branding) — these would land via `master` mirror but get displaced in Phase 3 brand split. If a sync re-introduces them in `main`, that's a brand-split regression.

## Cadence

- **New upstream tag:** sync within 1 week.
- **Security fixes between tags:** cherry-pick the specific commit onto `main` rather than syncing the full master.
