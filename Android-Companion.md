# Android Companion

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.71](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.71) · Windows app `0.9.5.71` · Roku receiver `0.9.53` · Updated 2026-09-25 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->

The Dowe LanCaster Android companion lets a phone control the Dowe LanCaster application running on a Windows PC. The PC remains the host for Roku discovery, media analysis, transcoding, casting, and diagnostics; the phone provides a synchronized mobile control surface.

## Requirements

- Dowe LanCaster v0.9.5.71 or newer running on the Windows PC.
- The Android phone and PC connected to the same trusted Wi-Fi or LAN.
- TCP port `8770` available for the companion service.
- UDP port `8771` available for automatic PC discovery.
- Android wireless debugging is required only when installing the APK wirelessly; it is not required for normal companion use.

## Pair the phone with the PC

1. Open Dowe LanCaster on the PC and select **Settings**.
2. In **Android Companion**, start the companion service if it is not already running.
3. Note the displayed PC endpoint in `IP:PORT` format and generate a one-time six-digit pairing code.
4. Open the Dowe LanCaster companion on the phone.
5. Wait for automatic discovery. If discovery is unavailable, enter the PC endpoint manually, such as `10.0.0.105:8770`.
6. Enter the six-digit code and select **Pair with PC**.
7. After pairing succeeds, the phone advances to the companion controls.

Pairing codes expire and rotate after successful use. Generate a new code when pairing another phone or retrying an expired code.

## Use the companion

- **Remote:** Navigate Roku, control playback and volume, enter text, and send supported TV power commands.
- **Link Cast:** Enter a media link, analyze it on the PC, start the Roku stream, or stop it.
- **Live Cast:** Start or stop the configured desktop, window, screen, and PC-audio stream.
- **Folder Cast:** Control the PC playlist with Previous, Play, Next, and Stop.
- **TeraBox, Settings, Apps, and Diagnostics:** These sections synchronize with the corresponding PC tabs as companion controls are exposed by the desktop service.

Selecting a companion section also selects the matching tab on the PC so both interfaces remain synchronized.

## Build and install the APK

Run `scripts\apk_installer.ps1` from PowerShell. Its interactive menu can locate the Android SDK, clean or build the project, install the APK, pair or connect through Android wireless debugging, and create an ADB tunnel.

The Android project is located at `src\DoweLanCaster.Android`. Debug APKs are intended for local testing. A distributable release APK should be signed with the project's release signing configuration.

## Connection troubleshooting

- Keep Dowe LanCaster open on the PC while pairing or using the companion.
- Confirm both devices are on the same non-guest network and client isolation is disabled.
- Allow Dowe LanCaster through Windows Firewall on private networks.
- If automatic discovery fails, use the exact endpoint shown by the PC.
- If the PC rejects the code, generate a new pairing code and enter all six digits before it expires.
- If controls stop responding, confirm that the selected Roku is still reachable from the PC; the phone does not connect directly to Roku.
- Android wireless-debugging pairing ports are temporary and are separate from the Dowe LanCaster companion port `8770`.

## Security model

The companion is intended for trusted local networks. Pairing requires a one-time code, and the protocol includes request-signing and replay-protection foundations. Do not expose the companion service directly to the public Internet or forward its ports through a router.

## Changes in v0.9.5.71

- Added the Android companion application with secure one-time-code pairing,
  automatic PC discovery, manual `IP:PORT` fallback, and the Dowe LanCaster
  application icon and startup splash.
- Added phone controls for Roku navigation, playback, volume, text entry,
  Link Cast, Live Cast, and Folder Cast actions while keeping the selected PC
  tab synchronized.
- Added an interactive PowerShell menu for building, cleaning, installing,
  wirelessly pairing, connecting, and tunneling the Android APK.
- Redesigned the Android remote with the existing Dowe LanCaster PC color
  palette, a sculpted chassis, rounded system controls, centered directional
  pad, grouped media controls, inline volume entry, and keyboard text dock.
- Redesigned both the embedded Windows remote and the resizable pop-out remote
  with the Option A gradient chassis, centered brand badge, aligned circular
  directional pad, grouped media and volume deck, and compact keyboard panel.
- Kept the pop-out remote command available in the PC remote section while
  removing it from the remote face itself.
- Kept Android pairing available when automatic discovery cannot find the PC.
- Corrected companion pairing JSON handling and ensured successful pairing
  advances from the pairing screen to the connected controls.
- Fixed the pop-out remote command wiring and preserved the existing PC remote
  handlers through the visual redesign.