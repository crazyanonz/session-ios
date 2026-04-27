# Contributing to PingPong Messenger

PingPong Messenger is a long-lived fork of [session-foundation/session-ios](https://github.com/session-foundation/session-ios). This document defines how we branch, commit, and ship without painful upstream merges.

## Branching model

| Branch | Purpose |
|---|---|
| `master` | Mirror of `upstream/master`. Fast-forward only. **Never commit directly.** |
| `main` | Default branch. Branched from `master`. Holds the reskin and fork-only features. PRs target this. |
| `feature/*` | Short-lived feature branches off `main`. PR into `main`. |
| `sync/upstream-YYYY-MM-DD` | Throwaway branches used to merge `upstream/master` into `main`. See [UPSTREAM_SYNC.md](UPSTREAM_SYNC.md). |

`master` exists only to track upstream. All work happens on branches off `main`.

## Commit convention

We use [Conventional Commits](https://www.conventionalcommits.org/) with one fork-specific addition.

**Standard types:** `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `build:`, `ci:`.

**Fork-only scope:** prefix the type with `pp` (or use a `pp(...)` scope) for changes that are *yours, not upstream*. This makes upstream merges easier — you can `git log --grep '^pp'` to see exactly what's fork-specific in a conflict.

Examples:
- `pp(theme): register PingPong themes`
- `pp(brand): rename bundle IDs to com.crazyanonz.pingpong.*`
- `pp(authenticator): add TOTP module`
- `feat: add typing indicator setting` (cherry-pick or backport from upstream — keep upstream-style)

**Sign-off required.** GPLv3 hygiene: every commit must end with `Signed-off-by: …`. Always commit with `-s`:

```bash
git commit -s -m "..."
```

To never forget, alias once after clone:

```bash
git config alias.c "commit -s"
# then use: git c -m "..."
```

`git config format.signoff true` does **not** add sign-off to ordinary commits (despite the name) — it only affects `git format-patch` output. Don't rely on it.

## Pull request checklist

Before requesting review, confirm:

- [ ] Branched off `main` (not `master`).
- [ ] No Session / Oxen / Whisper trademarks or assets introduced.
- [ ] All tests pass locally (see below).
- [ ] If this is your first contribution, you've added yourself to [`AUTHORS`](../AUTHORS).
- [ ] Commits are signed off.
- [ ] Bundle IDs / display name / theme defaults are not regressed back to upstream values.

## Running tests

From Xcode: `⌘U` runs the active scheme's tests. The relevant test bundles are:

- `SessionTests`
- `SessionUIKitTests`
- `SessionUtilitiesKitTests`
- `SessionMessagingKitTests`
- `SessionSnodeKitTests`

CLI equivalent (slow — Xcode is faster for iteration):

```bash
xcodebuild \
  -project Session.xcodeproj \
  -scheme Session \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  test
```

## Reporting issues

Use the GitHub issue templates. Search existing issues first. Upstream Session bugs should be filed against [session-foundation/session-ios](https://github.com/session-foundation/session-ios/issues), not here.
