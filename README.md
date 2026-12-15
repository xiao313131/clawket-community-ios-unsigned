# Clawket community unsigned iOS IPA (build repo)

Public GitHub Actions build that compiles an **unsigned** community IPA of [Clawket](https://github.com/p697/clawket) so you can self-sign on your own Apple ID.

- Upstream: https://github.com/p697/clawket
- Commit: `cd8d7d94235a9350a085124c8dfd62ddef927b77`
- Version: 4.0.0
- Bundle id: `com.p697.clawket`
- License: AGPL-3.0-only (upstream)

## Community flags

- `CLAWKET_OFFICIAL_BUILD=0` (not production / TestFlight official)
- RevenueCat left unconfigured (no `EXPO_PUBLIC_REVENUECAT_*` keys, `EXPO_PUBLIC_REVENUECAT_ENABLED` unset)
- `EXPO_PUBLIC_UNLOCK_PRO` unset

## Output

Workflow artifact: `clawket-4.0.0-community-ios-unsigned.ipa` (unsigned; no App Store / TestFlight upload; no Apple identity used for signing).

This repository only hosts the workflow. The Actions job checks out upstream Clawket at the pinned commit.
