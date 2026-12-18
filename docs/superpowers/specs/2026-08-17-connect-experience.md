# Connect experience

## Scope

This document describes the connected-workspace loading state, terminal reveal,
and sidebar Disconnect action.

## Connect loading state

`AppModel.opened` represents both an opening and an active SSH session. While an
ID is opened but has no usable terminal pane, the status card shows a disabled
**Connecting…** button with an indeterminate spinner; Stop remains available.
The Connecting/Stop row takes precedence over transient `Loading`, `Unknown`,
and `Busy` poll states so Start cannot appear during setup. Normal lifecycle
cleanup restores Connect if setup ends early.

## Terminal reveal and remote setup

The primary terminal is revealed as soon as its SSH PTY produces its first
output. If no output arrives, a ten-second fallback reveals the mounted pane.
Neither shell integration nor Claude hook injection blocks the terminal or
restarts the active shell.

After first output, DevSpace installs OSC 7 shell integration and then Claude
notification hooks as best-effort background setup. Running these commands in
sequence avoids overlapping remote setup work. Shell integration applies to
shells opened afterward. A shell-integration failure does not prevent Claude
hook setup or make the terminal unusable.

## Verification

Tests cover first-output reveal, timeout fallback, stale handoff rejection, and
terminal actions remaining available while shell setup is in progress.
