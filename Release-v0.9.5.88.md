# Dowe LanCaster v0.9.5.88

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.88](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.88) · Windows app `0.9.5.88` · Roku receiver `0.9.53` · Updated 2026-10-18 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.88](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.88)
- Release date: 2026-10-18 UTC
- Windows application: `0.9.5.88`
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

- Qualify WPF controls in the Roku password prompt so the Windows release
  compiles with both WPF and Windows Forms enabled.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.88-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.88-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.