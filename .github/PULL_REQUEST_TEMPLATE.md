<!-- Brief description of what this PR changes and why. -->

## Checklist

- [ ] Branched off `main` (not `master`).
- [ ] No Session / Oxen / Whisper trademarks or assets introduced.
- [ ] Tests pass locally (`SessionTests`, `SessionUIKitTests`, `SessionUtilitiesKitTests`, `SessionMessagingKitTests`).
- [ ] Commits are signed off (GPLv3 hygiene — `git commit -s` or repo's `format.signoff = true`).
- [ ] If first contribution: added myself to `AUTHORS`.
- [ ] If touching upstream files: `docs/ARCHITECTURE_FORK.md` updated to reflect the new edit point.
- [ ] If introducing a new fork-only module: it lives in its own top-level directory (`Session/PingPong/`, `PingPong<X>/`) with one-line wiring from upstream files.

## Type

<!-- Delete those that don't apply. -->

- `feat` — backportable feature
- `fix` — backportable bugfix
- `pp(<scope>)` — fork-only change (theme, brand, authenticator, etc.)
- `docs`, `chore`, `refactor`, `test`, `build`, `ci`

## Upstream impact

<!-- Will this conflict with future upstream syncs? If yes, explain mitigation. -->
