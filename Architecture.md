# Architecture

Dowe LanCaster contains a .NET 8 Windows WPF controller/streaming application and a Roku SceneGraph receiver.

```text
Source
  Ã¢â€Å“Ã¢â€â‚¬ local file Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€Â
  Ã¢â€Å“Ã¢â€â‚¬ folder item Ã¢â€â‚¬ FFmpeg transcode Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€Â¤
  Ã¢â€Å“Ã¢â€â‚¬ desktop/window + audio Ã¢â€â‚¬ FFmpeg Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€Â¤
  Ã¢â€â€Ã¢â€â‚¬ public URL Ã¢â€â‚¬ yt-dlp Ã¢â€â‚¬ FFmpeg Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€Â¤
                                             Ã¢â€“Â¼
                                Local HTTP/HLS endpoints
                                   TCP 8765Ã¢â‚¬â€œ8768
                                             Ã¢â€â€š
                         ECP launch on 8060   Ã¢â€â€š
                                  Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€â‚¬Ã¢â€Â¤
                                             Ã¢â€“Â¼
                                  Roku SceneGraph receiver
```

## Windows project

`src\DoweLanCaster.Windows` targets `net8.0-windows` and produces `DoweLanCaster.exe`. The project explicitly configures its startup object, executable/product identity, icon, author, description, copyright, repository, package tags, release notes, readme, logo, proprietary license, latest analyzer level, and code-style enforcement.

Primary technologies:

- WPF for the main UI and dynamic themes
- Windows Forms APIs where capture or folder integration requires them
- ASP.NET Core for embedded HTTP/HLS servers
- FFmpeg/ffprobe for detection, capture, transcoding, and HLS
- yt-dlp for public page extraction
- NAudio for WASAPI system-output loopback
- System.Speech for fixed-grammar Windows voice recognition

## Service responsibilities

- `RokuDiscoveryService`: SSDP, LAN fallback scanning, and device-info probes.
- `RokuClient`: ECP commands, text, app listing/launch, receiver launch, and player state.
- `NetworkHelper`: selects the best PC IPv4 address for the selected Roku.
- `MediaStreamingServer`: File Cast on TCP 8765.
- `LiveStreamingServer` and `LiveCaptureService`: Live Cast on TCP 8766.
- `MediaLinkExtractorService` and `UrlStreamCaptureService`: URL detection/extraction and Link Cast on TCP 8767.
- `FolderPlaylistService` and `LocalFileHlsTranscoder`: Folder Cast and HLS on TCP 8768.
- `EncoderDetectionService`: enumerates CPU and hardware H.264 encoders.
- `AudioDeviceService` and `AudioBackendService`: capture/audio-source integration.
- `SettingsService`: persists Roku, encoder, audio, folder, playlist, and theme preferences.
- `ThemeService`: updates application resource brushes for light/dark mode.

## Settings

Persisted settings include the last Roku IP, preferred encoder, bitrate, frame rate, audio source, system-audio option, last folder, recursive folder scanning, repeat mode, auto-next, and Dark Mode.

## Roku receiver

`src\DoweLanCaster.Roku` contains the manifest, BrightScript source, SceneGraph component, and icons. The manifest is 0.8.0 and declares HD/FHD UI support. The packaged receiver accepts launch parameters, detects HLS when required, and plays centered/scaled video.

## Media and security

Transcoded workflows output H.264/AAC HLS. File Cast intentionally serves the original media. Local stream endpoints are unauthenticated and intended only for a trusted LAN. URL extraction does not circumvent access controls.

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.77](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.77) · Windows app `0.9.5.77` · Roku receiver `0.9.53` · Updated 2026-09-29 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
