# Dowe LanCaster

Dowe LanCaster is a Windows-to-Roku LAN casting, playlist, live-streaming, link-streaming, voice-control, and remote-control application.

The current release is **v0.9.0**. The Windows client is a 64-bit .NET 8 WPF application, and the companion Roku SceneGraph receiver is installed through Roku developer mode.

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

Dowe LanCaster does not bypass DRM, subscriptions, paywalls, protected playback, authentication requirements, or site access controls. Casting servers are unauthenticated LAN endpoints intended for a trusted private network. Do not expose ports 8765–8768 to the public internet.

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
> **Current release snapshot:** [GitHub release v0.9.0](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.0) · Windows app `0.9.0` · Roku receiver `0.9.0` · Updated 2026-08-20 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

<!-- AUTO:NEW-IN-RELEASE:START -->
## New in v0.9.0

### Improved Link Cast webpage extraction
Link Cast now resolves public webpage URLs with bundled yt-dlp and falls back
to detecting standard video, source, Open Graph, JSON, MP4, WebM, and HLS
references embedded in the page. Required Referer and browser headers are
passed to FFmpeg. DRM, authentication, paywalls, and access controls are not
bypassed.

### Complete Dark Mode control styling
Dark Mode now provides readable colors for dropdowns, tabs, buttons, disabled
controls, lists, selections, hover states, and standard WPF system controls.
<!-- AUTO:NEW-IN-RELEASE:END -->
