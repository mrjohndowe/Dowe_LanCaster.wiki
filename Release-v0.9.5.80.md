# Dowe LanCaster v0.9.5.80

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.80](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.80) · Windows app `0.9.5.80` · Roku receiver `0.9.53` · Updated 2026-10-02 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.80](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.80)
- Release date: 2026-10-02 UTC
- Windows application: `0.9.5.80`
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

- Removed the default approximately 100-second HTTP timeout from the shared
  AirPlay relay. Long-running AirPlay playback now remains connected for the
  full video instead of stopping while the PC stream continues.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.80-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.80-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.