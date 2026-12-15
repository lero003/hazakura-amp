# Handoff

## Current State
- Hazakura Amp is a menu-bar system audio boost utility with a Safari YouTube companion remote.
- Current version: **v0.4.2** (build 8), notarized Developer ID.
- Native app owns all system audio processing. YouTube content script does not use Web Audio for boost.
- Audio path: Core Audio process tap (mute) + ScreenCaptureKit capture + ring buffer + gain ramp + soft limiter + 3-band EQ + AVAudioEngine output.

## Recent Changes
- v0.4.2 is the first GitHub-published **notarized** build. Safari no longer needs Develop → “Allow unsigned extensions”.
- Packaging still strips AppleDouble `._*` so plain `unzip` does not break codesign.
- Install-note heredocs no longer interpolate `unzip`.
- In-app Safari `SFErrorDomain:1` copy mentions unnotarized / unsigned-extension reset.

## Decisions
- Direct distribution path is Developer ID + notarize + staple, not TestFlight / Mac App Store.
- Previous GitHub tags (`v0.4.1-dev`, `v0.4.1-developer-id`, `v0.4.1-developer-id-2`) stay immutable. Use `v0.4.2` for Safari installs.

## Tests
- `xcodebuild ... test` — **67 tests, 0 failures** (2026-09-04).
- Notarization: `HAZAKURA_NOTARY_KEYCHAIN_PROFILE=hazakura-notary ./scripts/build_dist.sh notarized` → Accepted, staple OK, `spctl` `accepted / source=Notarized Developer ID`.
- Local unzip of `HazakuraAmp-v0.4.2-notarized.zip`: no `._*`, codesign valid, stapler valid, version 0.4.2 (8).

## Distribution
- GitHub prerelease: `v0.4.2` with `HazakuraAmp-v0.4.2-notarized.zip` + SHA256SUMS + INSTALL.txt.
- Local zip is gitignored under `spike/core-audio-tap/dist/`.
- Notary credentials: keychain profile `hazakura-notary` (do not commit).
- Single entry: `cd spike/core-audio-tap && ./scripts/build_dist.sh notarized`

## Risks / Unknowns
- YouTube DOM for captions button can change; selectors are best-effort.
- Video-ended boost reset depends on `ended` events and SPA navigation rebinding.
- EQ + high boost can still clip; limiter reduces but does not eliminate distortion.
- Other-machine Safari smoke still needs a human: unzip → `/Applications` → launch → quit Safari fully → enable extension without Develop menu → YouTube remote.

## Next Actions
1. Other-Mac install from GitHub `v0.4.2` and Safari smoke.
2. Optional: Notarized DMG / Sparkle auto-update.
3. Optional product: persist gain/EQ, launch-at-login.

## Avoid
- Do not add ad blocking, sponsor skipping, downloads, or Web Audio as the primary boost path.
- Do not expand into a full YouTube suite or app-level mixer without an explicit product decision.
- Do not move published GitHub tags; cut a new patch instead.
