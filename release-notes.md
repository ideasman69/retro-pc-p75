# Final source revision — 30 December 2026
- Supersedes restore-ready checkpoint after owner fresh rebuild. Exact AUTOEXEC.BAT, CONFIG.SYS, SYSTEM.INI, PROTOCOL.INI, OEM0/1/2.INF and runtime mTCP tree from final_v2.zip. WIN.INI from final.zip (later supplied WININI.WRI is not the INI). No unrelated WRI included.
- Paths: D:/DRIVERS for hardware, D:/SOFTWARE/MTCP for DOS networking. Preserve UNISOUND, SHSUCDX /C before SMARTDRV /X 2048 128, LH RTSPKT 0x60. No DOS mouse TSR.
- Windows sharing disabled; ~50 MiB permanent swap, 4 MiB file cache, patched FastDisk disk access and VFAT file access. Original and patched Ontrack SHA-1 values match expected; floppy image remains explicitly Git-trackable despite generic .img ignore.
- Added FTP binary-mode guidance and FTPSRV_CLOBBER_FILES true; raw exported MTCP.CFG archived. No server-side binary enforcement or custom executable. Overwrite setting is a post-export recommendation; not independently confirmed on physical PC.
- Appended final Windows status and ScanDisk screenshots for both drives; captured physical backup identity and computed hashes. Independent image verification and Windows cross-volume binary integrity test remain unreported.
- Rebuilt checksum manifest. Full disk images, password-list files and OS installation media remain outside Git. FTP password deliberately retained (private repo).

## Carry-over for separate 386 project
Review boot script against actual machine paths: SHSUCDX /C high and before SMARTDRV, test SMARTDRV cache size and CD detection; apply binary FTP client transfers and optionally FTPSRV_CLOBBER_FILES true. Revisit Windows 32-bit disk/file access with that machine’s separately validated overlay/driver/geometry and 8 MB RAM. Do not copy P75 BIOS settings, Realtek packet driver, P75 swap/cache values or config exports into the 386. This revision does not change the 386 archive.

## Hardware photo restoration — 31 December 2026

- Recovered 29 owner-uploaded component photographs, including component/PCB sides, label and connector views. See [photo gallery](photos/hardware/README.md) for original filename mapping.
- Added links in relevant component documentation and refreshed the checksum manifest. No changes to boot configuration, Windows configuration, drivers, or mTCP files.

## Final BIOS and POST evidence — 31 December 2026

- Added all eight final owner-supplied BIOS/POST photographs and transcribed all six setup screens. Corrected boot order to A,C and primary slave to Auto.
- Recorded POST-confirmed 75 MHz CPU, 256 KB Pipelined Burst L2, EDO rows 2/3, 6488MB LBA Mode 4 HDD and Mode 4 CD-ROM, serial/parallel addresses and PCI IRQs (IDE 14, Realtek 11, S3 10). Updated related restoration docs and rebuilt checksum manifest. No changes to startup files, drivers or Windows/mTCP configuration.
