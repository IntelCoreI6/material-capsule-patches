# Premium private test patches

Morphe patches for private owner-testing builds of:

- **Material Capsule 20.8** — package `com.pryshedko.mtisland`, version code 208
- **Pro Launcher v2.4.6** — package `app.prolauncher`, version code 279

The project is based on [MorpheApp/morphe-patches-template](https://github.com/MorpheApp/morphe-patches-template) and is not affiliated with Morphe or either app's developer.

Repository: <https://github.com/IntelCoreI6/premium-patches>

## Downloads

Prebuilt downloads are attached to the [v1.1.0 release](https://github.com/IntelCoreI6/premium-patches/releases/tag/v1.1.0):

- `patches-1.1.0.mpp` — Morphe patch bundle for both apps
- `Pro_Launcher_v2.4.6_279_autopro.apk` — already patched and signed Pro Launcher v2.4.6 build
- `Material_Capsule_20.8_208_autopro.apk` — already patched and signed Material Capsule 20.8 build

## Patches

### Material Capsule — Auto-unlock Pro features

Makes Material Capsule's Pro entitlement readers report an active entitlement:

- The encrypted entitlement reader returns `true`.
- The DataStore-to-entitlement flow emits `true` to every observer, which covers the app's premium feature gates.
- PairIP's `LicenseClient.checkLicense(Context)` entry point returns immediately, so the Play “Get this app from Play” paywall is not shown on the re-signed test build.

No Play purchase, product key, authentication button, or extra UI is needed. The patch does not change the Play Billing implementation or any other app behavior.

### Pro Launcher — Auto-unlock Pro membership

RevenueCat's responses are mapped into an immutable `app.prolauncher.data.SubscriberInfo` object, and every premium feature gate in Pro Launcher 2.4.6 reads its `isPro()` getter. The patch makes that getter return `true` immediately:

- The initial default state is treated as Pro before RevenueCat responds.
- Entitlement updates after a RevenueCat response or network error are also treated as Pro.
- Because the single entitlement getter is covered, no separate feature-gate patches are needed.

The patch leaves the RevenueCat integration, network requests, preferences, and Play Billing untouched. The target build does not contain PairIP, and this patch adds no license-check bypass.

The supplied v2.4.6 download is the base module of a split install: its manifest declares `android:requiredSplitTypes="base__abi,base__density"` while the companion splits are not present. Android rejects that base APK by itself with `INSTALL_FAILED_MISSING_SPLIT`. The patch also removes those two split metadata attributes, which matches what Morphe does when it merges a split archive. They are already absent from a merged APK, so the cleanup is then a no-op.

## Compatibility

| App | Package | Verified version | Input | Minimum Android |
| --- | --- | --- | --- | --- |
| Material Capsule | `com.pryshedko.mtisland` | 20.8 (208) | Base APK | 12 (API 32) |
| Pro Launcher | `app.prolauncher` | v2.4.6 (279) | Base APK | 12 (API 32) |

Both compatibility declarations use `version = null`, so Morphe will offer the relevant patch for new builds of the same package. The fingerprints have been verified against the versions above. They use code structure and stable entitlement symbols rather than a whole-method hash. If a future build changes the matched structure, the patch fails while resolving its fingerprint instead of silently patching an unrelated method.

Material Capsule's obfuscated entitlement reader and Flow mapper are matched by coroutine strings, field access, and call order. Pro Launcher's getter is matched by its non-static zero-argument boolean signature, its `this` boolean-field read followed by return, and a class-level guard for the `SubscriberInfo` shape and non-obfuscated `isPro` symbol. Re-check these anchors when testing a major new build.

## Build

Set `ANDROID_HOME` to an installed Android SDK (API level 36 build tools), then run from the repository root:

```powershell
$env:ANDROID_HOME = 'C:\path\to\Android\Sdk'
.\gradlew.bat generatePatchesList
.\gradlew.bat buildAndroid
```

Run `buildAndroid` **last** so the resulting `.mpp` is the Android bundle and not the JVM-only artifact produced during the patch-list step. The bundle is written to `patches/build/libs/patches-1.1.0.mpp` and must contain `classes.dex` at its root.

## Apply and install

1. Load the `.mpp` bundle in Morphe Desktop or Morphe Manager.
2. Patch the original base APK and select the patch compatible with its package:
   - **Auto-unlock Pro features** for Material Capsule
   - **Auto-unlock Pro membership** for Pro Launcher
3. Install the patched APK. Android requires uninstalling the Play-signed copy first because the signing key changes. Back up app data first if needed.

Alternatively, install the already patched APK for either app from the v1.1.0 release.

## Validation

Both patches were resolved with the Morphe Desktop CLI using `--validate` and verified with `--verify-with-sdk=...`, and the final `.mpp` archive contains `classes.dex`. For Pro Launcher v2.4.6, the CLI reported a single applied patch, DEX/SDK verification passed, and the rebuilt `classes.dex` contains the modified `SubscriberInfo.isPro()` method. Decoding the patched APK confirms the method now begins with `const/4 v0, 0x1` followed by `return v0`.

The patched Pro Launcher APK installs on an Android 15 x86_64 emulator after the split metadata cleanup and launches without an app crash. A runtime probe run through ART against the installed package constructs the default `SubscriberInfo` (whose stored flag is `false`) and calls `isPro()`: the unpatched control reports `PROBE isPro=false`, while the patched APK reports `PROBE isPro=true`. This confirms the injected getter executes correctly on Android, not only in static DEX verification.

The supplied Pro Launcher base APK does not include its companion ABI/density splits. On the emulator, both the unpatched control and the patched base launch but show an empty Compose root; this is a limitation of the split-less input, not the entitlement patch. Full UI gate interaction was therefore not possible with only the supplied base file. The manifest cleanup allows the base to install, but install the complete split set if you need the full launcher UI.

## Private testing only

This project is for the app owner's private test builds. The patches intentionally bypass the apps' entitlement checks and are not production licensing changes. Use them only on apps and devices you own or are authorized to test.

## License

GPL-3.0, inherited from the Morphe patches template.
