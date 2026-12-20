# QOS Main GUI Shell

The Main profile's graphical shell as a standalone QOS Portable SDK app.
The shell uses the SDK's `mods/` import paths for shared QOS modules.
SDK 0.9.0 supplies the compiler, runtime and graphics host.

On Apple Silicon, install the QOS Portable SDK 0.9.0 archive from the
[desktop-v0.9.0 release](https://github.com/hyperswine/qos/releases/tag/desktop-v0.9.0) with
`qosmeta install --archive /path/to/qos-portable-0.9.0-macos-arm64.tar.gz`.
Keep its `SHA256SUMS` beside it, or pass the archive digest with `--sha256`.
This SDK uses Clang and `ld.lld` from your PATH.

From this repository:

```sh
qos build
mkdir -p data
qos disk create data/qos-guishell.disk
qos run
```

Main starts in the HUD: installed apps in the dock on the left, each opening
in a window of its own, with the open windows along the bottom and recents on
the right. Keys go to the focused window. F2 switches to the launcher grid
and back.

Create the disk once. Reuse it on later launches to keep its contents. The
SDK ships no desktop apps: each app is its own project, built with
`qos build` and added with `qos disk add`, for example
[qos-clock](https://github.com/hyperswine/qos-clock):

```sh
qos disk add data/qos-guishell.disk ../qos-clock/build/clock.qa
```

Use `qos run . --disk PATH` to select a different disk. A disk-only launch
opens the Main shell bundled with the SDK.

Open this repository as its own VS Code workspace. Its workspace settings
clear any user-level `fpr.home` override so the FP-RISC extension can use
the SDK selected by `qos.toml` for diagnostics and module navigation.

## Checking extracted apps

Editor and Files get two independent sessions each. The HUD selects their
controls from the attached app ID, so renaming an archive leaves the controls
unchanged. Each tab opens the standard desktop entry and keeps its own state.

With the six distribution apps, run this from the shell checkout on a fresh
test disk. The test opens every app, types into Editor, switches tabs in
Editor and Files, and checks Terminal output from `ls /`. The forced build
picks up changes outside the test directory.

```sh
work=$(mktemp -d)
(cd ../qos-distribution && fpr sol disk.sol "$work/main.disk")
qos build -f tests && qos run tests --disk "$work/main.disk"
```

Expect `shell sessions: HOLDS`. An installed SDK predating the QOS legacy
index cleanup may still log a missing `apps/index` at boot.
