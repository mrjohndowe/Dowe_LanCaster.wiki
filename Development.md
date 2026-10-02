# Development

## Prerequisites

- Windows 10 or later
- .NET 8 SDK
- PowerShell
- FFmpeg and ffprobe
- yt-dlp
- Roku developer mode and a test Roku
- Windows speech recognizer and microphone for Voice Control testing
- Inno Setup when building the installer

## Repository layout

| Path | Purpose |
| --- | --- |
| `src\DoweLanCaster.Windows` | WPF Windows application, models, resources, settings, and services. |
| `src\DoweLanCaster.Roku` | Roku manifest, BrightScript, SceneGraph component, and icons. |
| `scripts` | Dependency setup, FFmpeg checks, Roku packaging, and portable release automation. |
| `installer` | Inno Setup definition. |
| `docs` | Feature, phase, release, checkpoint, and system-audio notes. |
| `dist` | Generated portable Windows and Roku artifacts. |
| `tools\ffmpeg` | FFmpeg toolchain. |
| `tools\yt-dlp` | yt-dlp executable. |
| `Dowe_LanCaster.wiki` | Dedicated GitHub Wiki repository, included by the main repository as a submodule. |

## Build

```powershell
.\SETUP-DEPENDENCIES.cmd
dotnet restore
dotnet build
```

The project uses nullable reference types, implicit usings, WPF, Windows Forms integration, latest analysis rules, and code-style enforcement. The development launch profile enables managed and native debugging.

If output is locked, close the application or stop the `DoweLanCaster` process before rebuilding.

## Package the Roku receiver

```powershell
.\scripts\Package-Roku.ps1
```

The package must preserve `manifest`, `source`, `components`, and image paths inside `dist\DoweLanCaster-Roku.zip`.

## Test matrix

- Startup: intro MP4 and PNG fallback.
- Discovery: SSDP, fallback scan, manual IP, saved Roku.
- Remote: every navigation, playback, replay, volume, power, text, app-list, and app-launch action.
- Voice: start/stop, all aliases, missing recognizer/microphone, confidence handling, and ECP delivery.
- Themes: all controls in light/dark mode and persistence across restart.
- Link Cast: direct URL, public page extraction, headers, reconnect, and failure limits.
- Live Cast: desktop, monitor, window, no audio, system audio, and DirectShow input.
- Folder Cast: mixed formats, recursion, ordering, shuffle, repeat, auto-next, failure skipping, and saved preferences.
- File Cast: compatible media and unsupported-codec behavior.
- Encoders: CPU baseline and each detected hardware path.
- Network: firewall denial, VPN/adapter selection, client isolation, and each streaming port.
- Packaging: portable ZIP, Roku ZIP, installer, icon/resources, license/readme/logo, and clean-machine launch.

## CI and source control

The Windows GitHub Actions workflow runs on pushes to `main`/`master`, pull requests, and manual dispatch. It installs .NET 8, prepares dependencies, builds the portable release, and uploads Windows and Roku artifacts.

The wiki is a separate Git repository/submodule. Commit and push wiki changes from inside `Dowe_LanCaster.wiki`; do not accidentally stage malformed or unrelated paths in that repository.

## Licensing

The software is proprietary and all rights are reserved. Copying, modification, distribution, sublicensing, reverse engineering, and derivative works require prior written permission from the copyright holder.

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.81](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.81) · Windows app `0.9.5.81` · Roku receiver `0.9.53` · Updated 2026-10-02 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
