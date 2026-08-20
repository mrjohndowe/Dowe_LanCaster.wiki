# Dowe LanCaster v0.9.0

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.0](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.0) · Windows app `0.9.0` · Roku receiver `0.9.0` · Updated 2026-08-20 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

## Release information

- Release: [GitHub release v0.9.0](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.0)
- Release date: 2026-08-20 UTC
- Windows application: `0.9.0`
- Roku receiver: `0.9.0`
- Target framework: `net8.0-windows`
- Runtime package: Windows x64, self-contained

## NuGet dependencies

| Package | Version |
| --- | --- |
| NAudio | 2.3.0 |
| System.Speech | 10.0.11 |

## What's new

### Improved Link Cast webpage extraction
Link Cast now resolves public webpage URLs with bundled yt-dlp and falls back
to detecting standard video, source, Open Graph, JSON, MP4, WebM, and HLS
references embedded in the page. Required Referer and browser headers are
passed to FFmpeg. DRM, authentication, paywalls, and access controls are not
bypassed.

### Complete Dark Mode control styling
Dark Mode now provides readable colors for dropdowns, tabs, buttons, disabled
controls, lists, selections, hover states, and standard WPF system controls.

## Release artifacts

- `Dowe-LanCaster-v0.9.0-Windows-x64.zip`
- `Dowe-LanCaster-v0.9.0-Setup.exe`
- DoweLanCaster-Roku.zip when included by the release build

## Compatibility and limits

Dowe LanCaster requires a Windows PC and a Roku on the same trusted LAN. It does not bypass DRM, paywalls, authentication, protected playback, or site controls.