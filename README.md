# DNS Changer — releases

Download and update feed for **DNS Changer**, a Windows desktop app for managing DNS resolvers per network adapter.

This repository hosts **release artifacts only** — the installer, its signature, and the update manifest. It does not contain source code.

## What the app does

- Lists every network adapter with its live DNS resolvers and whether they came from DHCP or were set statically.
- Measures real resolution latency for the built-in DNS profiles.
- Checks how a domain resolves through each resolver, surfacing filtering and the actual answers.
- Applies a profile to one adapter or all of them as one transaction: the change is verified after it is written, and rolled back to the exact previous configuration if anything fails.
- Clears back to DHCP, and can revert an apply to the previous resolvers until the app is restarted.

Supported on Windows 10 (1809 or later) and Windows 11.

## Download and install

Open the **Releases** page and download `DNS Changer_<version>_x64-setup.exe`.

> The installer is **unsigned**: on first run Windows shows “Windows protected your PC”. Choose **More info → Run anyway** to continue — this is expected for this distribution.

Installation is per-machine and asks for administrator approval once. The app itself runs without administrator rights; only a DNS write asks for approval, once per change.

## Automatic updates

Installed copies check the update feed published in this repository. Each update is verified with a minisign signature before it is installed.
