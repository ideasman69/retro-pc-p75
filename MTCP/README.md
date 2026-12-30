# mTCP (2026-12-23)
Owner-supplied P75 tree from final_v2.zip. Install to D:\SOFTWARE\MTCP. RTSPKT.COM v3.40, PACKETINT 0x60; DHCP and FTPSRV validated. FTP.BAT initializes the packet driver with only 0x60 and runs DHCP; do not rerun it from DOSNET. MTCP.EX is an old minimal fallback only.

Live MTCP.CFG is the exported file plus FTPSRV_CLOBBER_FILES true (recommended final adjustment, not separately retested); original export archived. Other runtime files, including FTPPASS.TXT, retain owner bytes. Do not publish this private repo. See [setup and transfer notes](../mtcp.md).
