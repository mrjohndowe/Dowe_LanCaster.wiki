# Dowe LanCaster v0.9.5.71

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.71](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.71) · Windows app `0.9.5.71` · Roku receiver `0.9.53` · Updated 2026-09-25 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.71](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.71)
- Release date: 2026-09-25 UTC
- Windows application: `0.9.5.71`
- Roku receiver: `0.9.53`
- Target framework: `net8.0-windows`
- Runtime package: Windows x64, self-contained

## NuGet dependencies

| Package | Version |
| --- | --- |
| Microsoft.ApplicationInsights.WorkerService | 3.1.2 |
| Microsoft.Web.WebView2 | 1.0.4191.47 |
| NAudio | 2.3.0 |
| System.Speech | 10.0.11 |

## What's new

### Added

- Added the Android companion application with secure one-time-code pairing,
  automatic PC discovery, manual `IP:PORT` fallback, and the Dowe LanCaster
  application icon and startup splash.
- Added phone controls for Roku navigation, playback, volume, text entry,
  Link Cast, Live Cast, and Folder Cast actions while keeping the selected PC
  tab synchronized.
- Added an interactive PowerShell menu for building, cleaning, installing,
  wirelessly pairing, connecting, and tunneling the Android APK.

### Changed

- Redesigned the Android remote with the existing Dowe LanCaster PC color
  palette, a sculpted chassis, rounded system controls, centered directional
  pad, grouped media controls, inline volume entry, and keyboard text dock.
- Redesigned both the embedded Windows remote and the resizable pop-out remote
  with the Option A gradient chassis, centered brand badge, aligned circular
  directional pad, grouped media and volume deck, and compact keyboard panel.
- Kept the pop-out remote command available in the PC remote section while
  removing it from the remote face itself.

### Fixed

- Kept Android pairing available when automatic discovery cannot find the PC.
- Corrected companion pairing JSON handling and ensured successful pairing
  advances from the pairing screen to the connected controls.
- Fixed the pop-out remote command wiring and preserved the existing PC remote
  handlers through the visual redesign.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.71-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.71-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.