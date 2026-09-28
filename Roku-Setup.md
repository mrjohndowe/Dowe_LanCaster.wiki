# Roku Setup

Dowe LanCaster uses a companion Roku SceneGraph receiver. The current receiver manifest is version **0.8.0** and supports HD and Full HD Roku UI resolutions.

## Sideload the receiver

1. Enable Roku developer mode using Roku's official developer-mode procedure.
2. Record the Roku IP address shown during setup.
3. From a PC on the same LAN, open `http://ROKU-IP`.
4. Sign in with the developer credentials configured on the Roku.
5. Upload `DoweLanCaster-Roku.zip` from the portable release or `dist` folder.
6. Install the package.
7. Re-sideload after receiver changes or when upgrading from an older Dowe LanCaster receiver.

A Roku normally permits one developer-sideloaded channel at a time. Installing a different development channel can replace Dowe LanCaster.

## Connect from Windows

1. Launch Dowe LanCaster.
2. Select **Scan for Roku Devices**.
3. Select the Roku in the device list.
4. If discovery fails, enter its IPv4 address and select **Add Roku by IP**.
5. Open Remote and send a directional command.
6. Start with a short known-good video before testing more complex workflows.

Automatic discovery uses SSDP plus a local-network fallback scan. Manual connection probes the Roku External Control Protocol service on TCP 8060.

## Receiver behavior

The Windows client launches the developer receiver with media type and stream URL parameters. The receiver identifies HLS when needed and plays the supplied stream with a centered, scaled SceneGraph video component.

The Roku must be able to connect back to the PC address advertised by Dowe LanCaster. A working Remote tab proves PC-to-Roku access on port 8060; it does not prove Roku-to-PC access to streaming ports 8765Ã¢â‚¬â€œ8768.

## Address changes

Dowe LanCaster saves the last Roku IP address. If DHCP changes it, scan again or enter the new address. A router DHCP reservation can keep the address stable.

See [Network and Ports](Network-and-Ports) and [Troubleshooting](Troubleshooting).

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.73](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.73) · Windows app `0.9.5.73` · Roku receiver `0.9.53` · Updated 2026-09-28 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
