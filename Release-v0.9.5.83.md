# Dowe LanCaster v0.9.5.83

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.83](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.83) · Windows app `0.9.5.83` · Roku receiver `0.9.53` · Updated 2026-10-11 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.83](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.83)
- Release date: 2026-10-11 UTC
- Windows application: `0.9.5.83`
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

- Added VLC IPTV mode with M3U/M3U8 import, channel browsing, filtering, VLC
  playback, and Roku casting.

### Fixed

- Corrected IPTV cast media metadata so the Windows release build compiles.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.83-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.83-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.