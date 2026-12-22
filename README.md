# Material Capsule private test patches

Morphe patches for a private owner-testing build of **Material Capsule 20.8** (`com.pryshedko.mtisland`, version code 208).

The patch is based on [MorpheApp/morphe-patches-template](https://github.com/MorpheApp/morphe-patches-template). It is not affiliated with Morphe.

Repository: <https://github.com/IntelCoreI6/material-capsule-patches>

Prebuilt downloads are attached to the [v1.0.1 release](https://github.com/IntelCoreI6/material-capsule-patches/releases/tag/v1.0.1):

- `patches-1.0.1.mpp` — Morphe patch bundle
- `Material_Capsule_20.8_208_autopro.apk` — already patched and signed test APK for version 20.8

## What the patch does

**Auto-unlock Pro features** makes the app's Pro entitlement readers report an active entitlement:

- The encrypted entitlement reader returns `true`.
- The DataStore-to-entitlement flow emits `true` to every observer, which covers the app's premium feature gates.
- PairIP's `LicenseClient.checkLicense(Context)` entry point returns immediately, so the Play “Get this app from Play” paywall is not shown on the re-signed test build.

The result is that Pro/premium features are enabled automatically. No Play purchase, product key, authentication button, or extra UI is needed.

The patch does not change the Play Billing implementation or any other app behavior.

## Compatibility

- App: Material Capsule
- Package: `com.pryshedko.mtisland`
- Version: not pinned; intended for internal testing on current and future Material Capsule builds
- Input: base APK
- Requirement: Android 12 or newer (the target APK's minimum SDK is 32)

The compatibility declaration has `version = null`, so Morphe will offer the patch for new Material Capsule versions without rejecting them as unsupported. The fingerprints identify the entitlement code by structure rather than by the current obfuscated class names. They have been verified against version 20.8; if a future build changes that structure, the patch fails when resolving a fingerprint instead of silently patching the wrong method. Re-check the fingerprint anchors when testing a major new build.

## Build

Set `ANDROID_HOME` to an installed Android SDK (API level 36 build tools), then run:

```powershell
$env:ANDROID_HOME = 'C:\path\to\Android\Sdk'
.\gradlew.bat buildAndroid
```

The patch bundle is written to `patches/build/libs/patches-*.mpp`.

## Apply and install

1. Load the generated `.mpp` bundle in Morphe Desktop or Morphe Manager.
2. Patch the original `Material_Capsule_20.8_208.apk` with **Auto-unlock Pro features** selected.
3. Install the patched APK. Android requires an uninstall of the Play-signed copy first because the signing key changes. Back up app data first if needed.

Alternatively, install `Material_Capsule_20.8_208_autopro.apk` directly from the v1.0.1 release.

## Private testing only

This project is for the app owner's private test builds. Do not publish the bundle or patched APK as a public release. The patch intentionally bypasses the app's entitlement and integrity checks; it is not a production licensing change.

## License

GPL-3.0, inherited from the Morphe patches template.
