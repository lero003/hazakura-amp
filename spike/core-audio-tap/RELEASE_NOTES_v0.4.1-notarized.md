# Hazakura Amp v0.4.1 — notarized

Product version is still **v0.4.1 (build 7)**. This is a **notarized re-release** of the Developer ID app. Earlier tags stay immutable.

## Why this re-release

Safari was treating the GitHub Developer ID zip as a developer / unsigned extension. Gatekeeper assessed the installed app as `Unnotarized Developer ID`. “Allow unsigned extensions” in Safari’s Develop menu then appeared necessary, and **that setting resets when Safari quits**.

Apple notarization + a stapled ticket is the direct-distribution fix. TestFlight / Mac App Store is not required for this path.

## Asset

Local packaging output (gitignored `dist/`):

- `HazakuraAmp-v0.4.1-notarized.zip`
- `HazakuraAmp-v0.4.1-notarized.SHA256SUMS`
- `HazakuraAmp-v0.4.1-notarized-INSTALL.txt`

SHA-256:

```text
729f4722c9e051199fff7a55f3ede67bc44cdc6f4038e156482e0b81bc58f23f  HazakuraAmp-v0.4.1-notarized.zip
```

## Signing / install expectations

- **Signed with:** Developer ID Application
- **Notarized and stapled.** Gatekeeper: `accepted / source=Notarized Developer ID`
- Target Macs do **not** need Developer portal device registration
- After install, allow system audio access when prompted (not microphone)

### Install

1. Unzip the archive (Finder or unzip are both OK)
2. Move `Hazakura Amp.app` to `/Applications`
3. Launch by double-clicking
4. Enable Safari extension: Safari → Settings → Extensions → Hazakura Amp  
   (no Develop menu / “Allow unsigned extensions”)
5. If Safari already had the old unnotarized build: fully quit Safari (`⌘Q`) and reopen before enabling

### Verify (optional)

```bash
codesign --verify --strict --deep --verbose=2 "Hazakura Amp.app"
xcrun stapler validate "Hazakura Amp.app"
spctl --assess --type execute --verbose "Hazakura Amp.app"
# expect: accepted / source=Notarized Developer ID
# codesign -dv should show: Notarization Ticket=stapled
```

## Rebuild locally

```bash
cd spike/core-audio-tap
export HAZAKURA_NOTARY_KEYCHAIN_PROFILE=hazakura-notary
./scripts/build_dist.sh notarized
```

## Not in this release

- GitHub Release upload of the notarized zip (optional follow-up)
- Notarized DMG / Sparkle auto-update
- App Store / TestFlight distribution

## Supersedes (for Safari installs)

- [`v0.4.1-developer-id-2`](https://github.com/lero003/hazakura-amp/releases/tag/v0.4.1-developer-id-2) — packaging-fixed but unnotarized
- [`v0.4.1-developer-id`](https://github.com/lero003/hazakura-amp/releases/tag/v0.4.1-developer-id) — broken Safari zip
- [`v0.4.1-dev`](https://github.com/lero003/hazakura-amp/releases/tag/v0.4.1-dev) — Apple Development / registered Macs only
