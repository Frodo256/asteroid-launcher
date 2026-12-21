# Contributing

This repository is a fork of [`AsteroidOS/asteroid-launcher`](https://github.com/AsteroidOS/asteroid-launcher).

## Branches

- `master` tracks the fork's main branch.
- `upstream/master` tracks the original AsteroidOS repository.
- Create feature/fix branches from `master` (for example `fix/...`, `feature/...`).

Keep `master` clean and do feature work on topic branches.

## Development workflow

1. Sync with upstream when needed:

   ```sh
   git fetch upstream
   git checkout master
   git merge --ff-only upstream/master
   ```

2. Create a branch:

   ```sh
   git checkout -b feature/my-change
   ```

3. Make a focused change.
4. Build locally or with the AsteroidOS Qt 6 SDK.
5. Test on hardware when the change affects runtime behavior.
6. Commit with a clear message describing the user-visible/runtime impact.

## Build checks

At minimum, make sure the project configures and builds:

```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

For watch-targeted changes, cross-build against the matching AsteroidOS Qt 6 SDK/sysroot before considering the change ready.

## Hardware testing notes

Launcher changes can affect core watch behavior. When relevant, include test notes for:

- watchface/home screen
- app open/close transitions
- gestures and panel navigation
- notifications
- ambient/AOD mode
- display on/off and power transitions
- battery/charging UI
- any device-specific behavior (model/build tested)

## Code style

- Follow existing QML/C++ style in the surrounding files.
- Prefer small, reviewable patches.
- Avoid unrelated refactors in bug-fix commits.
- Keep user-visible behavior changes documented in commit/PR notes.

## Translations

Translation files live in `i18n/`. Do not hand-edit generated `.qm` artifacts; source translation updates should be made in `.ts` files or via the project's normal translation workflow.

## Reporting upstream-worthy fixes

If a fix is generally useful for AsteroidOS, open a PR against upstream after validating it on hardware.
