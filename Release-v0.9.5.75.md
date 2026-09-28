# Dowe LanCaster v0.9.5.75

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.75](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.75) · Windows app `0.9.5.75` · Roku receiver `0.9.53` · Updated 2026-09-28 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.5.75](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.75)
- Release date: 2026-09-28 UTC
- Windows application: `0.9.5.75`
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

- Added saved Link Playlist libraries. Save link queues as Dowe LanCaster
  playlist files and reopen them later.
- Added VLC playlist import for `.m3u`, `.m3u8`, and `.xspf` files. Public
  HTTP/HTTPS entries and their available VLC titles are imported into Link
  Playlist; local or unsupported entries are skipped safely.
- Added a Link Playlist section to the Android companion app with controls to
  add a link, start the queue, and stop the queue on the paired PC.

## Release artifacts

- `Dowe-LanCaster-v0.9.5.75-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.5.75-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.