# Installation

## Requirements

- A 64-bit Windows 10 or later PC
- A Roku device or Roku TV on the same trusted LAN
- Roku developer mode for sideloading the receiver
- Windows Firewall access on Private networks
- For source builds, the .NET 8 SDK and PowerShell
- For Voice Control, an installed Windows speech recognizer and working default microphone

Transcoded and URL workflows require FFmpeg and ffprobe. Page extraction requires yt-dlp. Source builds restore NAudio 2.3.0 for WASAPI loopback capture and System.Speech 10.0.11 for voice recognition.

## Portable release

1. Download and extract `DoweLanCaster-Windows-x64.zip`.
2. Keep the extracted folder intact; do not separate `DoweLanCaster.exe` from `Resources` and `tools`.
3. Sideload `DoweLanCaster-Roku.zip` by following [Roku Setup](Roku-Setup).
4. Run `DoweLanCaster.exe`.
5. Allow Dowe LanCaster through Windows Firewall on Private networks.
6. Scan for a Roku, select it, and test the Remote tab.

The application is self-contained for Windows x64. FFmpeg, ffprobe, yt-dlp, the Roku receiver ZIP, resources, and startup instructions are copied into the packaged distribution.

## Windows installer

The repository includes an Inno Setup definition under `installer\DoweLanCaster.iss`. It targets 64-bit Windows 10 or later, installs under Program Files, creates a Start-menu shortcut, offers an optional desktop shortcut, supports uninstall, and can launch the application after setup.

Release maintainers must supply the correct version to Inno Setup. The definition currently contains a 0.7.0 fallback constant, while the application is 0.8.0; do not publish an installer that relies on that stale fallback.

## Build from source

```powershell
.\SETUP-DEPENDENCIES.cmd
dotnet restore
dotnet build
```

Dependency setup installs FFmpeg/ffprobe under `tools\ffmpeg` and yt-dlp under `tools\yt-dlp`.

For complete portable artifacts:

```powershell
.\BUILD-RELEASE.cmd
```

Expected output:

- `dist\DoweLanCaster-Windows-x64.zip`
- `dist\DoweLanCaster-Roku.zip`

## First-run checklist

- Roku and PC are on the same non-guest IPv4 LAN.
- Windows identifies the active network as Private.
- Firewall access is enabled only for trusted networks.
- The current Dowe LanCaster receiver is sideloaded.
- Diagnostics reports FFmpeg.
- Diagnostics reports yt-dlp when Link Cast page extraction is needed.
- A Windows speech recognizer and default microphone are available for Voice Control.
- The selected Roku responds to an on-screen Remote command.

Next: [Roku Setup](Roku-Setup) and [Casting Guide](Casting-Guide).

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.44](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.44) · Windows app `0.9.5.44` · Roku receiver `0.9.44` · Updated 2026-09-09 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
