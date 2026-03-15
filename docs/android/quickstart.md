# Android Quickstart

## Prerequisites
- Java 17 JDK
- Android SDK packages:
  - `platform-tools`
  - `platforms;android-35`
  - `build-tools;35.0.0`
  - `cmdline-tools;latest`
- Gradle wrapper from this repo (`apps/android/gradlew.bat` on Windows)
- Optional Rust bridge prerequisites:
  - Rust toolchain
  - Android NDK (`ANDROID_NDK_HOME` or `ANDROID_NDK_ROOT`)
  - `cargo-ndk` (`cargo install cargo-ndk`)

## Windows SDK Setup
The build that succeeded on Windows used:

- Temurin/OpenJDK 17
- SDK root at `D:\SW`
- `sdkmanager.bat` located at `D:\SW\cmdline-tools\bin\sdkmanager.bat`

Official downloads:

- JDK 17 download page: <https://adoptium.net/temurin/releases/?version=17>
- JDK 17 direct download/API link: <https://api.adoptium.net/v3/binary/latest/17/ga/windows/x64/jdk/hotspot/normal/eclipse>
- Android Studio download page: <https://developer.android.com/studio>
- Android SDK command-line tools docs: <https://developer.android.com/tools/sdkmanager>
- Android command-line tools direct package: <https://dl.google.com/android/repository/commandlinetools-win-14742923_latest.zip>

Install the required SDK packages:

```powershell
D:\SW\cmdline-tools\bin\sdkmanager.bat --sdk_root=D:\SW --licenses
D:\SW\cmdline-tools\bin\sdkmanager.bat --sdk_root=D:\SW "platform-tools" "platforms;android-35" "build-tools;35.0.0" "cmdline-tools;latest"
```

Create a local SDK pointer at `apps/android/local.properties`:

```properties
sdk.dir=D\:\\SW
```

`local.properties` is local-only and ignored by git.

## Build Steps
Build from `apps/android` with the wrapper:

```powershell
.\gradlew.bat :app:assembleRemoteOnlyDebug
.\gradlew.bat :app:assembleOnDeviceDebug
```

APK outputs:

- `apps/android/app/build/outputs/apk/remoteOnly/debug/app-remoteOnly-debug.apk`
- `apps/android/app/build/outputs/apk/onDevice/debug/app-onDevice-debug.apk`

## Remote Server Setup
To connect from Android to a desktop host, start the Codex app server so it listens on a network interface instead of `127.0.0.1`.

Windows PowerShell:

```powershell
codex app-server --listen ws://0.0.0.0:8390
```

Allow inbound Windows Firewall access for the Codex port:

```powershell
New-NetFirewallRule -DisplayName "Litter Codex 8390" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8390
```

If your install exposes the standalone binary instead:

```powershell
codex-app-server --listen ws://0.0.0.0:8390
```

Linux/macOS:

```bash
codex app-server --listen ws://0.0.0.0:8390
```

Then connect from Android using the desktop machine's IP address and port `8390`.

Notes:

- If Windows Defender Firewall prompts for access, allow it on the network you use for the phone.
- The Android app's manual `Codex` connection defaults to port `8390`.
- Discovery probes for Codex servers on ports `8390` and `4222`.

## On-Device Variant Notes
`onDeviceDebug` built successfully in this checkout with the existing native payload at:

- `apps/android/app/src/main/jniLibs/arm64-v8a/libcodex.so`

If that file is missing in another checkout, rebuild or re-download the bundled/native assets before relying on the on-device flavor.

Optional Rust JNI bridge rebuild:

```bash
./tools/scripts/build-android-rust.sh
```

## Modules
- `:app`
- `:core:network`
- `:core:bridge`
- `:feature:discovery`
- `:feature:sessions`
- `:feature:conversation`
