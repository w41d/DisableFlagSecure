# Changelog

## v5.0.2 — Android 17 / ColorOS 17

Base: [LSPosed/DisableFlagSecure](https://github.com/LSPosed/DisableFlagSecure) `main`
(`7cf0f1f` Support ColorOS 17 screenshots and screen recording),
targetSdk 37 / compileSdk 37.1 (Android 17).

### Changes

- **Android 17 (SDK 37)**: build with `compileSdk 37.1`, `targetSdk 37`.
- **ColorOS 17**: verified on ColorOS 17.0.0 (Android 17 / SDK 37).
  The framework hook points are still present with unchanged signatures:
  - `WindowState.isSecureLocked`
  - `WindowStateAnimator.createSurfaceLocked` / `WindowManagerService.relayoutWindow`
  - `ActivityTaskManagerService.registerScreenCaptureObserver`
  - `WindowManagerService.registerScreenRecordingCallback`
  - `DisplayControl.createVirtualDisplay` / `VirtualDisplayAdapter.createVirtualDisplayLocked`
  - `ScreenCaptureInternal$CaptureArgs.mSecureContentPolicy`
  - `nativeCaptureDisplay` / `nativeCaptureLayers`
  - `OplusLongshotMainWindow.hasSecure`
  - `OplusInfoMonitor.registerSfEvent`
- **ColorOS 17 obfuscation note**: `com.oplus.screenshot` no longer exposes
  `OplusScreenCapture` / `ScreenshotHardwareBuffer` (classes are obfuscated).
  Those hooks now hit `ClassNotFoundException` and are skipped safely; screenshot
  and screen-record interception is handled by the framework hooks above.
- **Diagnostics**: `onModuleLoaded` logs `sdk` / `sdk_full` / `release` so it is
  easy to confirm the module is loaded on Android 17.
- **Descriptions**: English/Chinese module descriptions now mention Android 17 /
  ColorOS 17 support.
- Version bumped to `5.0.2`.

### Notes

- Requires LSPosed (API 102+). Has no effect without root/LSPosed.
- Hooks target AOSP / ColorOS framework classes, not a specific device model.
  Minor ColorOS 17 builds that change framework method signatures may need a
  re-check.

### Artifact

- `EnableScreenshot-5.0.2-android17.apk`
  (debug-signed build, `versionName=5.0.2`, `versionCode=21000`,
  `minSdk=31`, `targetSdk=37`).
