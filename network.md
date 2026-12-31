# Network — Surecom EP-320X-R

## Identification

| Field | Installed card |
|---|---|
| Manufacturer / model | Surecom EP-320X-R |
| Controller | Realtek RTL8139C |
| Rear label | EP-320X-R-1/6A [4.0]; Y-P105080 001706 |
| Interface | PCI |
| PCI vendor:device | 10EC:8139 |
| POST resource | IRQ 11; bus 0, device 13, function 0 |
| DOS packet software interrupt | 60h (not the physical IRQ) |

![RTL8139C component side](photos/network/rtl8139c-component-side.webp)

![Surecom solder side and identification label](photos/network/rtl8139c-solder-side.webp)

[Complete network gallery](photos/network/README.md).

## Configuration

PCI Realtek RTL8139C. Windows for Workgroups Realtek driver installed and confirmed working with SMB shares to retrieve games. Final POST reports PCI 10EC:8139 at IRQ 11 (bus 0, device 13, function 0); see [BIOS resources](motherboard.md). Actual IP, MAC, machine name, I/O and exact installed driver version still to be recorded. The supplied mTCP files include private machine-specific settings and FTP credentials; these are retained and trackable in the private repo by explicit owner request.

WFW boots its network stack with C:\WINDOWS\NET START. The supplied P75 Realtek WFW311 installer files match the earlier staged driver package byte-for-byte; see [drivers/RTL8139](drivers/RTL8139/README.md). Final [Windows settings](config/windows/README.md) include TCP/IP-32 3.11b and native Realtek NDIS driver; file/print sharing disabled. Earlier settings are historical only.

For DOS-only networking use LH RTSPKT.COM at software interrupt 0x60 and mTCP, not the UMC driver used on the 386. Avoid loading the packet driver and WFW network stack simultaneously. See [mTCP setup](mtcp.md).

Keep legacy SMB and FTP on the isolated retro network, not exposed to the Internet.
