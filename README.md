# Asteroid Launcher

Asteroid Launcher is the AsteroidOS homescreen, launcher, notification surface, and Wayland compositor. It is built with Qt 6, QML, QtWayland, and an embedded [Lipstick](lipstick/) compositor base.

This repository is a fork of [`AsteroidOS/asteroid-launcher`](https://github.com/AsteroidOS/asteroid-launcher) used for local fixes and feature development.

## What this repository contains

- `src/` — launcher/compositor application code and QML UI.
- `lipstick/` — embedded Lipstick library used by the launcher.
- `i18n/` — translation sources (`.ts`).
- `CMakeLists.txt` — top-level CMake build.

The main executable is `asteroid-launcher`. Most launcher UI is compiled into the binary (Qt QML/AOT compilation), so QML changes require rebuilding the launcher.

## Build dependencies

This project targets the AsteroidOS Qt 6 stack.

Common dependencies (names vary by distribution/build environment):

- CMake >= 3.6
- Qt 6: Core/Gui/Qml/Quick/DBus/WaylandCompositor (private headers required)
- Qt 6 ShaderTools / LinguistTools (translations)
- `AsteroidApp6` CMake package
- `timed-qt6`
- `mlite6`
- MCE / MCE Qt bindings
- systemd / dbus / dbus-glib
- libngf-qt6
- usb-moded-qt6
- Nemo keepalive

For cross-compiling, use an AsteroidOS Qt 6 SDK/sysroot that provides these packages.

## Building

### Native / SDK build

```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

Install to a staging directory:

```sh
DESTDIR="$PWD/stage" cmake --install build
```

### Cross-build with an AsteroidOS Qt 6 SDK

Source the SDK environment first, then configure and build:

```sh
source /path/to/oecore-x86_64-qt6/environment-setup-armv7vehf-neon-oe-linux-gnueabi

cmake -S . -B build-qt6 \
  -DCMAKE_INSTALL_PREFIX=/usr \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_LIBDIR=lib

cmake --build build-qt6 -j"$(nproc)"
DESTDIR="$PWD/stage" cmake --install build-qt6
```

If the SDK is missing development packages required by CMake/pkg-config (`timed-qt6`, `mlite6`, `mce`, `mce-qt6`, `keepalive`, `ngf-qt6`, `usb-moded-qt6`, etc.), install/extract the matching `-dev`/runtime packages into the sysroot before configuring.

## Testing on a watch

Asteroid Launcher runs as a user-session service on the watch.

Typical checks after installing a test build:

```sh
opkg files asteroid-launcher
/usr/bin/asteroid-launcher --help
```

After replacing the binary/package, restart the session service or reboot the watch so the new launcher is loaded.

Useful runtime areas to verify after launcher changes:

- Home screen/watchface rendering
- App switching and launcher gestures
- Notifications and quick panel
- Ambient mode / always-on display behavior
- Screen on/off transitions
- Bluetooth/power/shutdown UI flows affected by the change

## Stutter fix (WallClock binding)

The display on/off handlers previously assigned `wallClock.enabled` directly. In QML, an imperative assignment removes an existing declarative binding, so the original `enabled: desktop.visible` binding was lost. That left `WallClock` ticking once per second even while an app was visible, causing periodic UI stutter.

The fix keeps the binding intact and gates display-off state through a dedicated property:

```qml
property bool clockForcedOff: false

WallClock {
    enabled: !clockForcedOff && desktop.visible
    updateFrequency: WallClock.Second
}
```

The compositor display transitions now set `clockForcedOff` instead of overwriting `wallClock.enabled`.

## Fork workflow

- `upstream` — `https://github.com/AsteroidOS/asteroid-launcher.git`
- `origin` — this fork

Suggested workflow for future work:

```sh
git fetch upstream
git checkout master
git merge --ff-only upstream/master
git checkout -b feature/my-change
```

Keep feature branches focused, rebase/merge from `master` as needed, and prefer small commits with hardware-test notes when a change affects runtime behavior.

## License

Asteroid Launcher is released under the BSD license. It is based on Glacier Home (BSD) and includes Lipstick components; see [COPYING.BSD](COPYING.BSD), [COPYING.MIT](COPYING.MIT), and [lipstick/README](lipstick/README).
