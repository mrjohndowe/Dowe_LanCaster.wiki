# Troubleshooting

Begin with the **Diagnostics** tab. It reports selected Roku information, local address, FFmpeg and yt-dlp state, encoders, stream information, and recent status.

## No Roku devices found

- Confirm PC and Roku are on the same trusted IPv4 LAN.
- Mark the Windows network as Private.
- Disable guest-network client isolation.
- Check multicast/SSDP filtering.
- Enter the Roku IP and select **Add Roku by IP**.
- If manual connection works, discovery is filtered but direct operation may still work.

## Remote works, but casting fails

This usually means TCP 8060 works from PC to Roku, while the Roku cannot reach the PC stream.

- Allow Dowe LanCaster through Windows Firewall on Private networks.
- Check TCP 8765, 8766, 8767, or 8768 for the active workflow.
- Disconnect a VPN temporarily or enable its local-LAN access.
- Confirm Diagnostics shows a reachable physical-LAN address.
- Re-sideload the v0.8.0 receiver.
- Test a short known-good H.264/AAC source.

## FFmpeg or yt-dlp is missing

Run:

```powershell
.\SETUP-DEPENDENCIES.cmd
```

A packaged installation should contain `tools\ffmpeg\ffmpeg.exe`, `ffprobe.exe`, and `tools\yt-dlp\yt-dlp.exe`. Direct-media Link Cast can work without yt-dlp, but page extraction cannot.

## Link analysis or playback fails

- Test a direct media URL to separate extraction from streaming.
- Update yt-dlp when supported sites change.
- Try CPU/libx264 before a hardware encoder.
- Reduce bitrate on a congested network.
- DRM, paywalls, logins, protected playback, and access controls are not bypassed.

## File Cast fails

File Cast serves the original file. Test a Roku-compatible H.264/AAC MP4. Use Folder Cast to transcode containers or codecs the Roku cannot play natively.

## Live video or audio fails

- Test **No Audio** to isolate video capture.
- Use **System Audio (Default Output)** for normal Windows playback.
- Confirm sound is playing through the current default output.
- For an input device, confirm FFmpeg detects its DirectShow name.
- Try CPU/libx264 and a lower bitrate/frame rate.

## Voice Control fails

- Install a Windows speech recognizer for the current language.
- Enable and test the default microphone.
- Permit microphone access for desktop applications.
- Select a Roku before starting recognition.
- Speak an exact supported phrase from [Remote, Voice Control, and Themes](Remote-Voice-Control-and-Themes).
- Check voice status and Diagnostics for recognition or ECP errors.

## Dark Mode does not persist

Toggle **Dark Mode**, then close the application normally. Confirm the application can write its settings. The physical remote remains dark by design in either theme.

## Build output is locked

Close Dowe LanCaster, or run:

```powershell
Get-Process DoweLanCaster -ErrorAction SilentlyContinue | Stop-Process -Force
dotnet restore
dotnet clean
dotnet build
```

## Installer version is wrong

The Inno Setup file has a 0.7.0 fallback constant while the application is 0.8.0. Supply the intended version during the installer build or update the definition before publishing.

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.75](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.75) · Windows app `0.9.5.75` · Roku receiver `0.9.53` · Updated 2026-09-28 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
