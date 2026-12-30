# Startup configuration — restore configuration

CONFIG.SYS and AUTOEXEC.BAT are byte-for-byte exports from final_v2.zip, ASCII with DOS CRLF. SHSUCDX /C high before SMARTDRV /X 2048 128, LH RTSPKT 0x60; all three profiles passed functional checks. Known-good original post-SBBASIC files in [creative baseline](../archive/config/creative-baseline/README.md).

| Profile | Purpose |
|---|---|
| WFW | Default after 10 seconds; IFSHLP and NET START, launches DOS prompt (run WIN manually) |
| DOSNET | Realtek RTSPKT + mTCP DHCP; no WFW network stack |
| GAMING | No networking; still initializes CD, disk cache and sound |

HIMEM from C:\WINDOWS; EMM386 NOEMS from C:\DOS; DOS=HIGH,UMB; load appropriate drivers high. No EMS in any P75 profile. No CuteMouse by owner choice. UMB placement depends on the P75 memory map; do not copy explicit ranges from another board.

## Deployment

1. Backup originals: COPY C:\CONFIG.SYS C:\CONFIG.PRE and COPY C:\AUTOEXEC.BAT C:\AUTOEXEC.PRE.
2. Verify C:\WINDOWS\HIMEM.SYS, C:\DOS\EMM386.EXE, SETVER.EXE, SMARTDRV.EXE and C:\WINDOWS\IFSHLP.SYS already exist.
3. Place CDROM and UNISOUND driver contents at D:\DRIVERS\CDROM and D:\DRIVERS\UNISOUND. Keep Creative Windows driver installed and C:\SB16 intact.
4. If using DOSNET, install the supplied MTCP/ contents in D:\SOFTWARE\MTCP, retaining the actual MTCP.CFG and PKTDRV/RTSPKT.COM (see [mTCP](../mtcp.md)). The old MTCP.EX is a fallback template only.
5. Copy the two config files to C:\, reboot, test WFW and GAMING; then DOSNET once staged.
6. Record MEM /C /P. If startup fails, bypass CONFIG/AUTOEXEC with F5 at the Starting MS-DOS message (or select lines with F8) and restore the PRE files.

Do not copy README files or host-only docs into DOS driver folders unless desired. Final paths are D:\DRIVERS and D:\SOFTWARE\MTCP; do not move these without updating all references.

Compare new installations against these exact exports and the [final Windows files](windows/README.md); recheck MEM /C /P if changes are made.
