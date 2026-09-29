# Dowe LanCaster v0.9.5.79

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.79](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.79) · Windows app `0.9.5.79` · Roku receiver `0.9.53` · Updated 2026-09-29 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.79](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.79)
- Release date: 2026-09-29 UTC
- Windows application: `0.9.5.79`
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

### Fixed

- Repaired the shared AirPlay service so port **8765** starts before other PC
  startup work and is retried whenever a cast prepares an AirPlay page.
- Corrected HLS segment routing through the shared AirPlay address. Folder,
  Link, and Live HLS streams now keep their `/live/` path when Safari loads
  the playlist and its video segments through port 8765.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.79-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.79-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.