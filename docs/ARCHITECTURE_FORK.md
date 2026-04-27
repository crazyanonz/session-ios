# Fork architecture

A living document of what's different in this fork vs. [session-foundation/session-ios](https://github.com/session-foundation/session-ios). Update this whenever a fork-only file is added or an upstream file is touched.

## Strategy

Keep upstream files untouched as much as possible. Fork-only behavior lives in **new files** under dedicated directories so upstream syncs rarely conflict.

The only files we deliberately edit in upstream's tree:

- **Theme registration** — one enum case added per new theme. Unavoidable.
- **First-launch theme default** — one call site change in the app delegate (or wherever default selection happens). Wrapped in a single helper from `Session/PingPong/`.
- **Bundle metadata** — `Info.plist` keys (`CFBundleDisplayName`, bundle IDs) overridden via xcconfig where possible to keep `.pbxproj` clean.
- **README.md** — fork-attribution notice prepended (don't replace; preserve upstream content).

Everything else is purely additive.

## Fork-only directories

These directories do not exist upstream. They are owned by this fork:

- `docs/` — this file and siblings (CONTRIBUTING, UPSTREAM_SYNC, RELEASING, LEGAL).
- `Session/PingPong/` *(planned, Phase 4)* — fork-only Swift entry points (theme defaults, brand-split helpers).
- `SessionUIKit/Style Guide/Themes/Theme_PingPong*.swift` *(planned, Phase 4)* — added theme files alongside upstream's `Theme_Classic*` etc.
- `PingPongAuthenticator/`, `PingPongVault/`, etc. *(planned, Phase 5)* — fork-only feature modules. Each is a separate target, wired into the app via a single line in the app delegate / tab bar.

## Upstream files we touch (and why)

This list is the surface area for merge conflicts. Keep it short.

| File | What we change | Why we have to |
|---|---|---|
| `README.md` | Prepend fork-attribution notice | Required by GPLv3; can't replace (must preserve upstream attribution) |
| `Session/Meta/Info.plist` | `CFBundleDisplayName` only | App name must read "PingPong Messenger" |
| `*.xcconfig` (TBD which) | Bundle ID + team overrides | Phase 3 brand split |
| `SessionUIKit/Style Guide/Theme.swift` (or wherever the enum lives — TBD) | Add enum cases for `pingPongDark`, `pingPongLight` | Theme system requires registered cases |
| App delegate (TBD path) | One-line call to `PingPongDefaults.applyDefaults()` | First-launch theme default |
| `Session/Meta/Images.xcassets/AppIcon.appiconset/` | Replace icon contents | Trademark scrub |
| `.github/ISSUE_TEMPLATE/*.yml` | Replace "Session" references with "PingPong" *(deferred — Phase 3)* | Trademark scrub; issue forms still mention upstream brand |
| `.github/PULL_REQUEST_TEMPLATE.md` | Replaced with fork-specific checklist (Phase 2) | Conventional Commits + `pp(...)` scope discipline |

## Current state (commit-by-commit)

- **2026-04-27 — Phase 0/1.1 complete.** Repo cloned, remotes configured, `master` mirrors upstream, `main` branched off `master`. No source code changes yet.
- **2026-04-27 — Phase 2 (this PR).** Governance docs added. No code changes.
- *Pending Phase 1.2:* first unmodified Simulator build to prove the toolchain.
- *Pending Phase 1.3:* tag `baseline/upstream-v2.15.2`.
- *Pending Phase 3:* brand split (bundle IDs, display name, asset replacement).
- *Pending Phase 4:* PingPong theme.
- *Pending Phase 5:* fork-only features (TBD).

Update this section every time a phase completes.
