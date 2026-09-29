# Dowe LanCaster v0.9.5.77

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.77](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.77) · Windows app `0.9.5.77` · Roku receiver `0.9.53` · Updated 2026-09-29 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.77](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.77)
- Release date: 2026-09-29 UTC
- Windows application: `0.9.5.77`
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

- Added **Skip Current Video** to Link Playlist in the Windows app and Android
  companion. Skipping stops only the active item and immediately proceeds to
  the next queued link without ending the rest of the playlist.
- Added a live Android companion playback readout with the current Link
  Playlist title, source link, and elapsed playing time.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.77-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.77-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.