# Dowe LanCaster v0.9.5.73

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.73](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.73) · Windows app `0.9.5.73` · Roku receiver `0.9.53` · Updated 2026-09-28 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.73](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.73)
- Release date: 2026-09-28 UTC
- Windows application: `0.9.5.73`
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

- Kept the Safari AirPlay session connected while Folder Cast advances to the
  next video. The existing player now receives the next HLS stream directly,
  rather than reloading the handoff page and losing its selected Roku.
- Reported the completion revision for the currently playing Folder Cast item,
  allowing a full AirPlay playlist to continue advancing automatically.
- Retried the FFmpeg download and added a fallback provider so a temporary
  503 response does not immediately fail the Windows build-artifact workflow.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.73-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.73-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.