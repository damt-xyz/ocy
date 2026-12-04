# Install and uninstall

Ocy runs on Windows 10 or 11 (64-bit). macOS and Linux are planned, using the same core; see the
[roadmap](../../ROADMAP.md).

## Microsoft Store

Get Ocy from the [Microsoft Store](https://apps.microsoft.com/detail/9P0JGC2QK1P9). The Store version is signed and
updates itself, and buying it supports development. It is a one-time purchase after a 15-day free trial, with no
subscription and no ads.

## Zip from GitHub

1. Download `Ocy-<version>-win-x64.zip` from the [latest release](https://github.com/damt-xyz/ocy/releases/latest).
   It holds `Ocy.exe` (about 12 MB) plus `LICENSE.txt`, `README.txt` and `THIRD-PARTY-NOTICES.txt`.
2. Unzip it anywhere, for example `Documents\Ocy`, and run `Ocy.exe`. Nothing to install.
3. Ocy appears in the tray as a small green sprout. Click it for settings; right-click to pause, take a short break
   now or quit.

The zip isn't code-signed yet, so Windows SmartScreen may warn on the first run: choose **More info → Run anyway**.
To start Ocy when you sign in, turn on **Start with system** in Settings.

## Where your data lives

Settings and stats are stored in `%APPDATA%\Ocy`. Upgrading from 0.1.x keeps them.

## Uninstall

- **Microsoft Store version:** uninstall it from Windows Settings → Apps.
- **Zip version:** quit Ocy from the tray and delete its folder, plus `%APPDATA%\Ocy` if you also want to remove your
  settings.
