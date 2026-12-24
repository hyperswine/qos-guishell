# Application-declared display handoff

Intent document for qos-guishell at `039f0ab`, 25 December 2026. The changes below are proposed.

## Why

The [window loop](../spectre/windows/main.fpr) recognizes a single launch command for `terra`. The [handoff worker](../spectre/handoff/main.fpr) saves the layout and prefixes the reply with `terra:`. This couples an otherwise reusable desktop lifecycle to one app and to the matching QOS loader.

## Intended behavior

An installed application declares its display mode, supported dimensions and required capabilities. Keep ordinary windows as the default. A fullscreen window can still use the compositor. Exclusive mode asks the session owner to release resources and restore the desktop on return.

The shell should resolve a launch against the installed app index, then send a versioned request containing an app ID and bounded layout data. The session owner checks the caller’s grants, available memory, display mode and package identity before suspension. A declaration requests access. Only the session owner can authorize it.

## First migration

Preserve the existing input adapter, window reducer and focus ordering. Share the worker setup and make restore and exit behavior explicit. Coordinate the protocol change with the QOS loader. Keep any legacy Terra reply translation in one adapter until both ends migrate.

If launch fails after suspension, restore the previous session once. If saved state is malformed, recover to a usable desktop. A stale reply must never resume another session.

## Acceptance and open questions

Install a second exclusive test app without rebuilding Main or GUI Shell. Launch it with Clock and Files open. Verify their geometry, focus and recent apps after normal exit, denied access and a crash. Test a mixed-version host and shell.

Decide who versions the saved layout and whether an app can request fallback to a composited window. Keep application-specific save data with the application.
