# Legal

PingPong Messenger is a fork of [session-foundation/session-ios](https://github.com/session-foundation/session-ios), licensed under the GNU General Public License v3.0 (GPLv3). This document summarizes the fork's legal obligations. It is not legal advice — consult a lawyer for anything material.

## License

PingPong Messenger inherits **GPLv3** from upstream Session iOS. See [`LICENSE`](../LICENSE).

GPLv3 obligations that apply when distributing builds (TestFlight External, App Store, or any other public distribution):

1. **Source availability.** The exact source for each distributed binary must be publicly available. We satisfy this with a git tag pushed to a public GitHub repo on every release; see [RELEASING.md](RELEASING.md).
2. **License preservation.** The `LICENSE` file and all upstream copyright notices stay intact — never delete or edit them.
3. **State changes.** A user-visible note that the software has been modified from upstream Session iOS. We do this in the in-app About screen and the README fork-attribution notice.
4. **No additional restrictions.** We can't add EULAs, anti-tampering clauses, or DRM that would restrict GPLv3 freedoms.

## Trademark

GPLv3 does **not** grant trademark rights. The Session name, logo, wordmark, and visual identity are property of the Session Technology Foundation. Same for Oxen and Whisper Systems references inherited from upstream history.

The fork's brand-split (Phase 3) replaces:

- App name → "PingPong Messenger"
- App icon, launch screen, onboarding illustrations
- All visible "Session" / "Oxen" / "Whisper" strings in UI

The `LICENSE` file keeps its original copyright and trademark notices — these are required by GPLv3 and document upstream's authorship. They are not a license to use the marks.

**Do not:**

- Reuse any Session / Oxen / Whisper logo or wordmark in the app, app icon, App Store listing, marketing materials, or website.
- Imply affiliation with or endorsement by the Session Technology Foundation.
- Use the domain `getsession.org` or any visually-confusing variant in app text or links (other than license-required attribution).

## Attribution

[`AUTHORS`](../AUTHORS) credits upstream Session iOS contributors as well as fork contributors. The README's fork-attribution notice links upstream and explains that PingPong Messenger is a non-affiliated fork.

The in-app About screen (added in Phase 3) must include:
- "Based on Session iOS by Session Technology Foundation" with a link to upstream.
- Link to the GPLv3 LICENSE.
- Link to the source repo at the tagged release commit.

## Privacy

Privacy posture inherits from upstream Session — onion-routed messaging, no central account binding, etc. Any fork-only feature that introduces telemetry, analytics, or external network calls **must** be documented before merging and must be off by default.

## Cryptography & export

Session iOS uses cryptography. Distributing it on the App Store requires a self-classification report (CCATS or self-classification number) for export compliance. App Store Connect has a yearly attestation. This is unchanged from upstream — track upstream's stance.

## App Store guidelines

App Store Review Guidelines apply on top of GPLv3. Areas to watch in particular:

- **5.0 Legal — Trademark and Copyright.** This is the most likely rejection vector for a fork. Brand-split must be airtight before submission.
- **2.5.2 / 4.7 Repackaging.** Apple flags apps that look like clones of existing App Store apps. PingPong's reskin (theme + assets) should be visibly distinct, not a recolor.
- **2.1 App Completeness.** Must be a complete app at submission — TestFlight betas excepted.
