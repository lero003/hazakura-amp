# Hazakura Amp v0.4.2 — notarized developer preview

**v0.4.2 (build 8).** First GitHub-published notarized build.

## Why v0.4.2

GitHub `v0.4.1-developer-id-2` was Developer ID signed but **not notarized**. Safari treated the embedded YouTube remote as a developer / unsigned extension, so “Allow unsigned extensions” appeared necessary and **reset when Safari quit**.

This release is Developer ID + Apple notarized + stapled. Safari Settings → Extensions is enough. The Develop menu workaround is not required.

## What’s in this build

- Same product as v0.4.1 (menu-bar boost, presets, 3-band EQ, YouTube remote)
- Notarized / stapled distribution zip that survives plain `unzip`
- Clearer in-app Safari guidance when `SFErrorDomain:1` still appears
- Install notes no longer interpolate `unzip` into the text

## Asset

- `HazakuraAmp-v0.4.2-notarized.zip`
- `HazakuraAmp-v0.4.2-notarized.SHA256SUMS`
- `HazakuraAmp-v0.4.2-notarized-INSTALL.txt`

SHA-256:

```text
40f156e165001b814b6e8bc7795ece836fc0c18b06bb78763456113797e7d6c4  HazakuraAmp-v0.4.2-notarized.zip
```

## Signing / install expectations

- **Signed with:** Developer ID Application
- **Notarized and stapled.** Gatekeeper: `accepted / source=Notarized Developer ID`
- Target Macs do **not** need Developer portal device registration
- After install, allow system audio access when prompted (not microphone)

### Install

1. Download `HazakuraAmp-v0.4.2-notarized.zip` and `HazakuraAmp-v0.4.2-notarized.SHA256SUMS`
2. Optional checksum:

   ```bash
   shasum -a 256 -c HazakuraAmp-v0.4.2-notarized.SHA256SUMS
   ```

3. Unzip (Finder or unzip are both OK)
4. Move `Hazakura Amp.app` to `/Applications`
5. Launch by double-clicking
6. Enable Safari extension: Safari → Settings → Extensions → Hazakura Amp  
   (no Develop menu / “Allow unsigned extensions”)
7. If replacing an older GitHub build: fully quit Safari (`⌘Q`) and reopen before enabling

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

- Notarized DMG / Sparkle auto-update
- App Store / TestFlight distribution
