# Installation, Distribution Packages & Building from Source

---

## 1. System & Hardware Requirements

### Workstation / Mobile Requirements
* **Windows**: Windows 10 or 11 (64-bit x64). Minimum 4 GB RAM (8 GB recommended for long sessions and video capture).
* **Android**: Android 10+ (API Level 29+). Supports `arm64-v8a`, `armeabi-v7a`, and `x86_64`.
* **External Media Dependency (FFmpeg)**: Required on Windows for H.264 screen video recording, AAC/Opus/FLAC multiplexing, and transparent Opus-to-WAV audio playback caching. The Portable ZIP distribution bundles `ffmpeg.exe` directly in the application root directory.

### Compatible Instruments
* **Primary Target**: **HBK 2255** Class-1 Sound Level Meter (Web-XI Open Interface, BZ-7400 licence where applicable).
* **Compatibility Target**: **B&K 2245** Class-1 Sound Level Meter.
* **Connection Interfaces**:
  1. **Instrument Access Point (AP) Mode**: Direct Wi-Fi to the meter's hotspot (e.g. `192.168.1.1`).
  2. **Phone / PC Hotspot (Wi-Fi)**: Meter joins your mobile/laptop hotspot (e.g. `192.168.137.x`).
  3. **Shared LAN / USB-C Ethernet**: Both devices on the same subnet (default USB/LAN fallback hint: `192.168.137.214`) with automatic `/24` subnet discovery.

---

## 2. Pre-Built Release Packages

Download pre-built binaries from **[GitHub Releases](https://github.com/GGadash/HBKG/releases)**:

### Windows Portable Standalone ZIP (`HBKG_Studio_v2.0.0_Windows_x64_Portable.zip`)
* **True zero-installation**: Right-click &rarr; **Extract All...** anywhere (Desktop, Documents, USB drive) and double-click **`hbkg.exe`**. *(Do not run from inside the ZIP preview window without extracting first.)*
* **No admin rights required**: No UAC prompts or Windows Registry edits.
* **SmartScreen notice**: If Windows shows *"Windows protected your PC"* for an un-signed open-source executable, click **More info &rarr; Run anyway**.
* **Included files**: `hbkg.exe`, `flutter_windows.dll`, `sqlite3.dll`, plugin DLLs, `ffmpeg.exe`, `data/app.so`, `data/flutter_assets/`, sample `audio/` library (with `audio/LICENSE.md`), `README.md`, `LICENSE`, `DISCLAIMER.md`, and `THIRD_PARTY_NOTICES.md`.

### Android Universal APK (`HBKG_Studio_v2.0.0_Android_Release.apk`)
* Universal fat APK (Android 10+ / API 29+) bundling native binaries for `arm64-v8a`, `armeabi-v7a`, and `x86_64`.
* **Direct Sideload Installation (Non-Play Store)**:
  1. Download the `.apk` from GitHub Releases (or transfer it manually to your phone) and tap it in your browser or File Manager.
  2. When prompted, allow **Install unknown apps** for that app.
  3. If Android / Google Play Protect displays a warning about an unrecognized developer or unverified app, tap **More details &rarr; Install anyway**.
  4. Grant **Local Network / Wi-Fi**, **Bluetooth (BLE)**, **Location** (for optional GPS geotagging & Wi-Fi/BLE scan), and **Microphone / Camera** (for multimedia field annotations) when prompted.
  5. *Upgrading note:* If installing a newer APK signed with a different key (e.g. switching from a debug-signed build to a release keystore build), uninstall the older app once first.

---

## 3. Building from Source

```bash
git clone https://github.com/GGadash/HBKG.git
cd HBKG
flutter pub get
dart analyze lib test
flutter test
```

### Windows Release Build
```powershell
# Or run .\build_windows.bat
flutter build windows --release
```
Output is generated in `build\windows\x64\runner\Release\`. Place `ffmpeg.exe` and `audio\` beside `hbkg.exe` when assembling a portable folder.

### Windows Setup Installer (Optional — Inno Setup 6)
Compile [`windows/installer/hbkg_setup.iss`](https://github.com/GGadash/HBKG/blob/main/windows/installer/hbkg_setup.iss) with [Inno Setup 6](https://jrsoftware.org/isdl.php) to produce a standard Windows installer targeting `Program Files\HBKG Studio`.

### Android Release Build & Keystore Signing
By default, `android/app/build.gradle.kts` checks for an untracked `android/key.properties` file and falls back to `debug` signing if none is present (allowing anyone to compile locally).

For production or Play Store distribution with a private release keystore:
1. Generate a keystore locally (keep the `.jks` file and passwords outside the repository!):
   ```powershell
   keytool -genkey -v -keystore android\hbkg-release-key.jks -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias hbkg_release
   ```
2. Copy [`android/key.properties.example`](https://github.com/GGadash/HBKG/blob/main/android/key.properties.example) to `android/key.properties` (already gitignored) and fill in your passwords.
3. Build the signed APK or App Bundle:
   ```powershell
   flutter build apk --release
   flutter build appbundle --release
   ```
