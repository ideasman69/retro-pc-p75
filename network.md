# Network — Surecom EP-320X-R

[Original component photographs](photos/hardware/network/).

PCI Realtek RTL8139C. Windows for Workgroups Realtek driver installed and confirmed working with SMB shares to retrieve games. Final POST reports PCI 10EC:8139 at IRQ 11 (bus 0, device 13, function 0); see [BIOS resources](motherboard.md). Actual IP, MAC, machine name, I/O and exact installed driver version still to be recorded. The supplied mTCP files include private machine-specific settings and FTP credentials; these are retained and trackable in the private repo by explicit owner request.

WFW boots its network stack with C:\WINDOWS\NET START. The supplied P75 Realtek WFW311 installer files match the earlier staged driver package byte-for-byte; see [drivers/RTL8139](drivers/RTL8139/README.md). Final [Windows settings](config/windows/README.md) include TCP/IP-32 3.11b and native Realtek NDIS driver; file/print sharing disabled. Earlier settings are historical only.

For DOS-only networking use LH RTSPKT.COM at software interrupt 0x60 and mTCP, not the UMC driver used on the 386. Avoid loading the packet driver and WFW network stack simultaneously. See [mTCP setup](mtcp.md).

Keep legacy SMB and FTP on the isolated retro network, not exposed to the Internet.
