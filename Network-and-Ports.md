# Network and Ports

Dowe LanCaster is designed for a trusted local IPv4 network. The Windows PC initiates Roku control requests, while the Roku connects back to PC-hosted media endpoints.

| Port | Protocol and direction | Purpose |
| --- | --- | --- |
| 1900 | UDP, PC Ã¢â€ â€ LAN | SSDP Roku discovery. |
| 8060 | TCP, PC Ã¢â€ â€™ Roku | Device probes, ECP remote commands, text, app listing/launch, receiver launch, and player state. |
| 8765 | TCP, Roku Ã¢â€ â€™ PC | File Cast direct-media server. |
| 8766 | TCP, Roku Ã¢â€ â€™ PC | Live Cast HLS server. |
| 8767 | TCP, Roku Ã¢â€ â€™ PC | Link Cast HLS server. |
| 8768 | TCP, Roku Ã¢â€ â€™ PC | Folder Cast HLS server. |

## Address selection

Streaming servers bind to all PC interfaces. NetworkHelper chooses the best local IPv4 address for reaching the selected Roku and advertises that address in the stream URL. Diagnostics shows the chosen address.

Multiple adapters, VPNs, virtual switches, and containers can cause the wrong address to be selected. If that happens, disable the conflicting adapter temporarily or configure the VPN to permit local-LAN traffic.

## Firewall guidance

Allow Dowe LanCaster on **Private** Windows networks. Do not forward ports 8765Ã¢â‚¬â€œ8768 through a router, expose them publicly, or enable the application on an untrusted Public network.

If Remote works but playback fails, port 8060 is reachable from PC to Roku, but the Roku may not be able to reach the relevant PC streaming port. Check Windows Firewall, third-party security tools, VPN routing, and access-point isolation.

## LAN requirements

- PC and Roku should be on the same reachable IPv4 LAN.
- Guest Wi-Fi and client isolation commonly block peer-to-peer traffic.
- Multicast filtering can block SSDP without blocking manual connection.
- A DHCP reservation can keep the Roku IP stable.
- Wired Ethernet or strong 5 GHz/6 GHz Wi-Fi improves high-bitrate live streams.

Use [Troubleshooting](Troubleshooting) for symptom-based checks.

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.79](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.79) · Windows app `0.9.5.79` · Roku receiver `0.9.53` · Updated 2026-09-29 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
