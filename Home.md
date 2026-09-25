# Dowe LanCaster

Dowe LanCaster is a Windows-to-Roku LAN casting, playlist, live-streaming, link-streaming, voice-control, and remote-control application.

The current release is **v0.9.5.12**. The Windows client is a 64-bit .NET 8 WPF application, and the companion Roku SceneGraph receiver is installed through Roku developer mode.

## Start here

1. Follow [Installation](Installation) to install the Windows application and its dependencies.
2. Complete [Roku Setup](Roku-Setup) to sideload and connect the receiver.
3. Choose a workflow in the [Casting Guide](Casting-Guide).
4. Learn the redesigned controls in [Remote, Voice Control, and Themes](Remote-Voice-Control-and-Themes).
5. Use [Troubleshooting](Troubleshooting) and the in-app Diagnostics tab when something fails.

## Features

| Feature | Purpose |
| --- | --- |
| Link Cast | Analyze a public, non-DRM page or direct media URL with yt-dlp and FFmpeg, then deliver Roku-compatible HLS. |
| Live Cast | Stream a desktop, monitor, or application window with optional system or input audio. |
| Folder Cast | Play a folder as a managed, transcoded playlist with sorting, shuffle, repeat, auto-next, and failure skipping. |
| File Cast | Serve one local file directly to the Roku. |
| Remote | Use a physical-remote-style controller, send text, list installed apps, and launch an app. |
| Voice Control | Send a fixed set of supported Roku commands using Windows speech recognition and the default microphone. |
| Themes | Switch the complete Windows interface between persistent light and dark themes. |
| Diagnostics | Inspect dependency, encoder, Roku, network, stream, and status information. |

## New in v0.8.0

- Redesigned Roku remote with dedicated navigation, OK, replay, playback, volume, voice, text, and app controls.
- Windows speech recognition for navigation, playback, replay, power, and volume commands.
- Persistent application-wide Dark Mode.
- System.Speech 10.0.11 added alongside NAudio 2.3.0.
- Versioned application, package, icon, repository, license, release-note, and analysis metadata.
- Roku receiver manifest updated to 0.8.0.
- Portable Windows ZIP, Roku receiver ZIP, installer definition, ClickOnce profile, and Git checkpoint assets.

## Important limits

Dowe LanCaster does not bypass DRM, subscriptions, paywalls, protected playback, authentication requirements, or site access controls. Casting servers are unauthenticated LAN endpoints intended for a trusted private network. Do not expose ports 8765â€“8768 to the public internet.

## Wiki contents

- [Installation](Installation)
- [Roku Setup](Roku-Setup)
- [Casting Guide](Casting-Guide)
- [Remote, Voice Control, and Themes](Remote-Voice-Control-and-Themes)
- [Network and Ports](Network-and-Ports)
- [Troubleshooting](Troubleshooting)
- [Architecture](Architecture)
- [Development](Development)
- [Building a Release](Building-a-Release)

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.71](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.71) · Windows app `0.9.5.71` · Roku receiver `0.9.53` · Updated 2026-09-25 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

<!-- AUTO:NEW-IN-RELEASE:START -->
## New in v0.9.5.71

### Added

- Added the Android companion application with secure one-time-code pairing,
  automatic PC discovery, manual `IP:PORT` fallback, and the Dowe LanCaster
  application icon and startup splash.
- Added phone controls for Roku navigation, playback, volume, text entry,
  Link Cast, Live Cast, and Folder Cast actions while keeping the selected PC
  tab synchronized.
- Added an interactive PowerShell menu for building, cleaning, installing,
  wirelessly pairing, connecting, and tunneling the Android APK.

### Changed

- Redesigned the Android remote with the existing Dowe LanCaster PC color
  palette, a sculpted chassis, rounded system controls, centered directional
  pad, grouped media controls, inline volume entry, and keyboard text dock.
- Redesigned both the embedded Windows remote and the resizable pop-out remote
  with the Option A gradient chassis, centered brand badge, aligned circular
  directional pad, grouped media and volume deck, and compact keyboard panel.
- Kept the pop-out remote command available in the PC remote section while
  removing it from the remote face itself.

### Fixed

- Kept Android pairing available when automatic discovery cannot find the PC.
- Corrected companion pairing JSON handling and ensured successful pairing
  advances from the pairing screen to the connected controls.
- Fixed the pop-out remote command wiring and preserved the existing PC remote
  handlers through the visual redesign.
<!-- AUTO:NEW-IN-RELEASE:END -->
