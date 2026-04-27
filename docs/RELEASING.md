# Releasing PingPong Messenger

This covers TestFlight and App Store builds. The fork is GPLv3 — every distributed binary requires a corresponding source publication. Read [LEGAL.md](LEGAL.md) before your first release.

## Versioning

`<upstream-version>+pp.<fork-iteration>`

Examples: `2.15.2+pp.1`, `2.15.2+pp.2`, `2.16.0+pp.1`.

- `<upstream-version>` is the latest upstream tag merged in. Bump when a new upstream sync lands on `main`.
- `<fork-iteration>` resets to `1` on every upstream bump, increments for every TestFlight/App Store build that ships from the same upstream base.

`CFBundleShortVersionString` shows `<upstream-version>` (Apple requires SemVer). `CFBundleVersion` (build number) increments monotonically across all builds — never resets.

## Pre-release checklist

- [ ] On `main`, working tree clean, up to date with `origin/main`.
- [ ] Latest upstream sync merged (or explicitly skipped — note why in release notes).
- [ ] All tests pass (`SessionTests`, `SessionUIKitTests`, `SessionUtilitiesKitTests`, etc.).
- [ ] Trademark sweep returns only license/attribution hits:
  ```bash
  grep -rni "loki-project\|getsession\.org\|oxen\|whisper systems" Session/ SessionUIKit/ \
    --include="*.swift" --include="*.plist" --include="*.strings"
  ```
- [ ] `CFBundleShortVersionString` and `CFBundleVersion` bumped.
- [ ] Release notes drafted (see below).
- [ ] Source tag pushed to GitHub (see GPLv3 step).

## Build & upload

1. Open `Session.xcodeproj` in Xcode.
2. Scheme: `Session`. Destination: `Any iOS Device (arm64)`.
3. Product → Archive.
4. Window → Organizer → Distribute App → App Store Connect → Upload.
5. Wait for App Store Connect to finish processing (5–30 min).
6. TestFlight tab → assign build to a tester group OR submit for App Store review.

## GPLv3 source publication

GPLv3 requires you to make the **exact source** of each distributed binary publicly available. Mechanics:

1. After a successful Archive, tag the commit:
   ```bash
   git tag release/v<upstream-version>+pp.<n>
   git push origin release/v<upstream-version>+pp.<n>
   ```
2. The tag must point at a public commit on `main`. Don't tag a private branch.
3. The "Source" link in the App Store listing (or in-app About screen) must resolve to the tag's tree on github.com/crazyanonz/session-ios.
4. If you ship a binary built from uncommitted changes, **don't ship it.** Commit, push, tag, then archive from the tagged SHA.

## Release notes

In `docs/releases/<version>.md`. Include:

- Upstream base version + link to upstream changelog for that range.
- Fork-only changes (search `git log --grep '^pp' release/<prev>..HEAD`).
- Known issues.

These notes feed App Store / TestFlight "What's New" copy and are required reading for the GPLv3 attribution paragraph.

## Apple Developer setup (one-time)

- Enroll in Apple Developer Program ($99/yr — required for TestFlight External and App Store).
- Create App ID `com.crazyanonz.pingpong` in the developer portal.
- Create matching App Group `group.com.crazyanonz.pingpong`.
- Create provisioning profiles for the main app + share extension + notification service extension.
- Create App Store Connect record (display name "PingPong Messenger", primary language EN).
- Push Notifications + Data Protection capabilities can be enabled once the App ID is set up; until then, leave them disabled in Xcode (see Phase 1.2 in the project plan).
