# Dowe LanCaster v0.9.5.74

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.74](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.74) · Windows app `0.9.5.74` · Roku receiver `0.9.53` · Updated 2026-09-28 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.74](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.74)
- Release date: 2026-09-28 UTC
- Windows application: `0.9.5.74`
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

- Added the Windows **Link Playlist** tab. Queue public media links, reorder
  them, and automatically stream each completed item to Roku through the same
  extraction, HLS, encoder, audio, and AirPlay path as Link Cast.

### Fixed

- Made the local web Roku remote send Home, Back, Power, absolute volume, and
  text commands to the selected Roku instead of leaving showcase buttons idle.
- Connected the web remote's Voice Control and Private Listening buttons to
  the Dowe LanCaster companion service on the PC.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.74-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.74-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.