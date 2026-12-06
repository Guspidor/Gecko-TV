# Gecko TV

Gecko for Android TV: the same catalogue, sources and player as
[Gecko for Windows](https://github.com/Guspidor/Gecko), with a ten-foot
interface driven by the remote. Peer-to-peer (Torrentio) is Windows-only.

## Install

1. Download the latest `Gecko-TV-*.apk` from [Releases](https://github.com/Guspidor/Gecko-TV/releases).
2. Copy it to a USB drive, or use `adb install`.
3. Open it with a file manager on the TV and accept the installation.

Gecko TV appears in the Leanback launcher with its banner. Android 6.0+ (API 23);
a WebView with HLS/DASH support is required (very old boxes may need an
update).

## Remote navigation

- Arrow keys move to the nearest element in that direction.
- Enter opens it; Back returns to the previous page or exits the player.
- The navigation pill stays on screen and the settings pages scale up.

## Same engine, same pages

The Rust engine runs inside the app and serves the interface locally. Windows,
mobile and TV share the same `assets/` pages: one feature or design change
ships to all three.

## Updates

This repository is the update channel for the TV version. Settings → About
reads the latest release here; publishing a TV build does not affect mobile or
Windows.

## Build

See the desktop repository README: `outils/plateformes.ps1` builds both Android
apps from the shared core.
