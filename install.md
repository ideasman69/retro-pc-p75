# Fresh installation — P75
Restore-ready source, not a bootable image. Owner-held DOS/WFW, TCP/IP-32, Logitech mouse installer (if needed) and games are separate.

## 1. Protect the existing installation
Take and verify a full physical-disk image before reinstalling; ideally rebuild on clone/spare. Back up D: separately. Confirm [BIOS/resources](motherboard.md) and existing FAT16 layout: C: system, D: sources, E: CD. Do not assume exact geometry; do not install 386's overlay or format a retained source partition. Install DOS 6.22 with owner-held media.
## 2. Stage drivers and Windows
Copy drivers/CDROM and drivers/UNISOUND to D:\DRIVERS\CDROM and D:\DRIVERS\UNISOUND. Stage other drivers in D:\DRIVERS. Copy entire MTCP/ contents to D:\SOFTWARE\MTCP including PKTDRV, MTCP.CFG and FTPPASS.TXT. Install WFW to C:\WINDOWS. Install [Realtek](drivers/RTL8139/README.md), TCP/IP-32, [S3](drivers/S3/README.md), [Creative](drivers/SB/README.md) with C:\SB16 and C:\WINDOWS; 800×600 64K small fonts; Windows PS/2 mouse as appropriate. Verify Windows audio, SMB and display. Disable Windows file/print sharing. Compare working INIs to [fresh-build exports](config/windows/README.md); do not overwrite with archived Micro House snapshot. Windows Setup source D:\SOFTWARE\WIN311 per WIN.INI.
## 3. Apply DOS startup profiles
After installers modify startup files, follow [deployment](config/README.md); confirm paths exist. WFW: NET START/IFSHLP, run WIN manually. DOSNET: LH RTSPKT, DHCP, then FTPSRV manually; use Binary mode in Beyond Compare and see [mTCP](mtcp.md); don't rerun FTP.BAT (it initializes again). GAMING: no network, CD/sound active. All profiles EMM386 NOEMS, UNISOUND, LH SHSUCDX /C before SMARTDRV /X 2048 128. No CuteMouse. Verify E: and MEM /C /P and SMARTDRV; prior comparable profiles ~614K conventional.
## 4. Windows storage optimization
Make a pre-FastDisk image. Follow [storage procedure](storage.md#32-bit-windows-disk-and-file-access), using verified [patched driver](drivers/ONTRACK/patched/ONTRACKW.386), not the original, not Micro House, not an overlay. Permanent ~50 MiB swapfile on C: (51440 KB recorded INI, 51408 KB active), disk access first, then file access at 4096 KB. Confirm active disk and C:/D: file access status.
## 5. Verify and image
- Test normal reboots, Windows sound/graphics/network; DOS mTCP, DHCP, FTP, Doom/Jill; CD and floppy read/write.
- Copy known expendable files C: to D: and vice versa in Windows; clean exit, cold boot and binary compare (FC /B or modern host hashes) against independently retained originals. DOS ScanDisk both drives; don't automatically repair unexpected corruption.
- Capture exact final root AUTOEXEC.BAT/CONFIG.SYS, Windows SYSTEM.INI/WIN.INI/PROTOCOL.INI, optional CONTROL.INI. Record final MEM /C /P, SMARTDRV and virtual memory status. No PWL files.
- Final whole-disk image with FTK Imager or equivalent, verify and retain all segments/report/hashes outside Git. Record filename and verification in [validation](validation.md) and [image record](archive/image-record.md).
- Prior memory diagnostic seven passes/zero errors; repeat if hardware changes. See [benchmarks](benchmarks.md) for reference, not data integrity proof.
