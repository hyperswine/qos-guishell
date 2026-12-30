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

Drag or resize a window all the way to any display edge. Maximizing uses
the entire display. **Auto-hide HUD** is on by default. When a window
overlaps Shortcuts, Recents, a badge or the Open bar, that group folds into
a mint bar at the nearest display edge. Hover over the bar to reveal its
controls. Move away to fold the group again. Hold Ctrl to reveal all groups.

To make covered groups fade instead, click **QOS MAIN** in the top left
and turn **Auto-hide HUD** off. If the menu is folded, hover over the top
bar first. The shell remembers your choice on the current QOS disk, including
an existing Off setting. If the menu shows “session only”, the change lasts
until you quit.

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

Expect `desktop edges: HOLDS` and `shell sessions: HOLDS`. The desktop checks
cover dragging, resizing, maximizing, overlap opacity, auto-hide, hover
and Ctrl targeting.
An installed SDK predating the QOS legacy
index cleanup may still log a missing `apps/index` at boot.

## Scripting

Scripts around this project (build, test, release and other tooling) are written in [Sol](https://github.com/hyperswine/fprisc), the scripting language of the FP-RISC toolchain, and run with `sol script.sol`. Write new scripts in Sol only: no new Bash or Python scripts.
