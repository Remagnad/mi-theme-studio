# Linux AppImage

Mi Theme Studio uses the same Tauri 2 + Rust + React application on Linux. The Linux release is an x86_64 AppImage; the Windows installer workflow remains separate and unchanged.

## Run the AppImage

1. Download `Mi-Theme-Studio_<version>_x86_64.AppImage` from the GitHub Release.
2. Make it executable: `chmod +x Mi-Theme-Studio_<version>_x86_64.AppImage`.
3. Run it from your file manager or terminal.

On systems without AppImage FUSE integration, run it with `--appimage-extract-and-run`.

## Android device integration

- Install Android SDK Platform-Tools and make sure `adb` is on `PATH`, or select the executable in Mi Theme Studio Settings.
- Enable USB debugging on the phone and authorize the computer.
- The AppImage contains the scrcpy 3.3.1 server used for in-app streaming and app inventory. It does not bundle ADB; the app discovers the host `adb` from `PATH`, `ANDROID_HOME` or `ANDROID_SDK_ROOT`.
- The optional separate scrcpy desktop window uses a host `scrcpy` executable from `PATH`. Install the distribution's scrcpy package to enable it. In-app streaming does not need the desktop client.

## Build on Linux

Use an x86_64 build host. The release workflow builds on Ubuntu 22.04 to keep the glibc baseline relatively old and maximize compatibility with distributions such as Fedora/Bazzite.

Install Tauri's Linux build dependencies (Ubuntu/Debian):

```sh
sudo apt-get update
sudo apt-get install -y build-essential curl wget file libwebkit2gtk-4.1-dev \
  libgtk-3-dev libxdo-dev libssl-dev libayatana-appindicator3-dev \
  librsvg2-dev patchelf
```

Then build:

```sh
npm ci
npm run typecheck
npm test
npm run fetch:scrcpy
npm run test:rust
npm run build:linux
```

The AppImage is written to:

```text
src-tauri/target/release/bundle/appimage/
```

`npm run build:linux` downloads the pinned scrcpy server asset and verifies its SHA-256 before packaging. It does not download the Windows scrcpy archive or alter the Windows build.

## Compatibility notes

AppImages bundle application dependencies, but they cannot make a binary compatible with a Linux system whose glibc is older than the build baseline. The workflow therefore uses Ubuntu 22.04. The artifact is x86_64; ARM builds are not produced by this workflow.

The AppImage is a distribution package, not a sandbox. Phone operations still require the user's host ADB installation and normal Android USB-debugging authorization.
