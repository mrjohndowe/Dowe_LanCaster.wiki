# Dowe LanCaster v0.9.5.78

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.78](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.78) · Windows app `0.9.5.78` · Roku receiver `0.9.53` · Updated 2026-09-29 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.78](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.78)
- Release date: 2026-09-29 UTC
- Windows application: `0.9.5.78`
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

- Link Playlist accepts new links while it is already streaming. New items are
  picked up in their added order after the current item completes.
- Added a shared AirPlay handoff service on port **8765**. Link Cast, Link
  Playlist, TeraBox, Live Cast, Folder Cast, and File Cast now provide the
  same AirPlay address while the service forwards the active tab's media.

### Fixed

- Kept a completed Link Playlist HLS stream available while Roku finishes its
  final segments, preventing the tail end of a video from disappearing during
  the transition to the next item.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.78-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.78-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.