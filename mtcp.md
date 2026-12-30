# mTCP — DOS networking
mTCP 2026-12-23 with Realtek RTSPKT.COM v3.40, using final_v2.zip. Copy MTCP/ contents to D:\SOFTWARE\MTCP including PKTDRV. DOSNET sets MTCPCFG=D:\SOFTWARE\MTCP\MTCP.CFG, loads LH RTSPKT.COM 0x60 (software interrupt only), checks ERRORLEVEL and runs DHCP. The earlier extra ISA IRQ/I/O arguments have been removed from FTP.BAT. DHCP lease fields reflect the exported machine and are refreshed by DHCP.

Boot DOSNET and run FTPSRV manually. FTP.BAT is an alternate manual initialization helper for a clean DOS session; it does not itself launch FTPSRV. Do not invoke it after DOSNET has initialized the packet driver. Use WFW separately for NDIS. Owner confirmed networking, DHCP and FTP on fresh build.

## Beyond Compare file transfer
Tools > Profiles > FTP profile > Transfer > Transfer type: Binary, not Auto/ASCII. Reconnect; inspect log for TYPE I for file transfers. ASCII mode may change line endings or introduce DOS Ctrl-Z (0x1A, displayed as SUB). Re-transfer affected files from trusted originals and binary-compare; do not blindly strip Ctrl-Z from legitimate DOS files. This was observed on the P75; full byte-for-byte copy test after the change was not reported.

## Overwrites
Active restore MTCP.CFG adds one line after the password-file path:

    FTPSRV_CLOBBER_FILES true

Restart FTPSRV after editing. This allows authenticated users with upload permissions to replace files without first deleting them; anonymous uploads remain protected. By default replacement is refused. This is the recommended final setting, added after the config export; physical-machine retest not separately reported. Original exported config is [archived](archive/config/fresh-build/MTCP.CFG). Back up originals before replacing files.

There is no documented server option to force binary mode. FTP_BIN_CMD_STUFF controls the DOS FTP client, not FTPSRV. Keep standard unmodified binaries. See [mTCP documentation](https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/net/mtcp/2025-01-10/mTCP_2025-01-10.pdf#page=51) and [Beyond Compare FTP settings](https://www.scootersoftware.com/v5help/profileftptransfer.html).

Keep FTP/SMB on isolated retro LAN. Actual password file retained by owner request in private repo, not for public sharing.
