# Casting Guide

Select a Roku before beginning. For transcoded workflows, first test the CPU encoder at a moderate bitrate, then switch to a detected hardware encoder after confirming compatibility.

## Link Cast

Use Link Cast for direct HTTP/HTTPS media URLs or public, non-DRM pages supported by yt-dlp.

1. Paste the URL.
2. Select **Analyze Link**.
3. Review the title, protocol, and detected source type.
4. Choose an encoder and quality.
5. Select **Stream to Roku**.

Direct-media detection can bypass yt-dlp. Page URLs are extracted with yt-dlp, including required HTTP headers, then FFmpeg reconnects and produces H.264/AAC HLS on TCP 8767. Protected, paywalled, authentication-gated, or extraction-blocked media is not supported.

## Live Cast

1. Select a desktop, monitor, or application-window capture source.
2. Select an audio option:
   - **System Audio (Default Output)** uses NAudio WASAPI loopback.
   - **No Audio** creates a silent stream.
   - A detected DirectShow microphone or input can be selected.
3. Choose an encoder, bitrate, and frame rate.
4. Start the stream.

Live Cast sends video and AAC audio through HLS on TCP 8766. System Audio uses a Windows named pipe to carry loopback PCM to FFmpeg and does not require Stereo Mix.

## Folder Cast

1. Choose a folder.
2. Enable or disable recursive subfolder scanning.
3. Arrange the playlist with move, sort, or shuffle controls.
4. For the first test, use CPU/libx264 at approximately 4000 kbps.
5. Select Play or double-click the desired starting item.

Supported extensions include MP4, M4V, MOV, MKV, WebM, AVI, MPEG/MPG, TS/M2TS/MTS, WMV, and FLV. Items are normalized through FFmpeg to Roku-friendly H.264/AAC HLS on TCP 8768.

Folder Cast provides Previous, Play, Next, Stop, move up/down, A-Z/Z-A sorting, shuffle, repeat off/one/all, automatic next-item playback, failed-item skipping, current-item display, and saved folder preferences.

## File Cast

1. Choose one local media file.
2. Select **Cast to Roku**.

File Cast serves the original file on TCP 8765, so the Roku must support the original container and codecs. Use Folder Cast when FFmpeg normalization is required.

## Remote and Voice Control

The physical-remote-style tab provides Back, Home, Replay, directional navigation, OK, rewind, play/pause, fast forward, volume controls, text entry, installed-app listing, and app launching. Commands use Roku ECP on TCP 8060.

Voice Control sends a fixed set of recognized commands using the default Windows microphone. See [Remote, Voice Control, and Themes](Remote-Voice-Control-and-Themes).

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.53](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.53) · Windows app `0.9.5.53` · Roku receiver `0.9.53` · Updated 2026-09-23 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
