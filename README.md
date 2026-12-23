# MobileGL-AAR

Builds an Android AAR of the [MobileGL](https://github.com/MobileGL-Dev/MobileGL) renderer from its latest source. No submodules: the workflow fetches MobileGL on every run.

## Build

1. Open **Actions → Build MobileGL AAR → Run workflow**.
2. Keep `ref` as `main` for the latest code, or enter a branch, tag or commit.
3. Download the `MobileGL-<commit>` artifact. It holds `MobileGL-<commit>.aar`.

## AAR contents

- `jni/arm64-v8a/libMobileGL.so` (arm64 only)
- minSdk 26, namespace `top.mobilegl.mobilegl`

An app with a lower `minSdk` needs this in its `AndroidManifest.xml`, and must only load the renderer on Android 8.0 or newer:

```xml
<uses-sdk tools:overrideLibrary="top.mobilegl.mobilegl" />
```

## License

The scripts in this repository are MIT licensed. The built AAR is MobileGL, which is [LGPL-3.0](https://github.com/MobileGL-Dev/MobileGL/blob/main/LICENSE).
