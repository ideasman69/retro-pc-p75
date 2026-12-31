# Windows for Workgroups 3.11
Fresh install acceptance: native Windows networking and sound working. See [fresh install](install.md).
1. Install DOS 6.22 and WFW from owner media, preserving D: source files (WIN.INI records D:\SOFTWARE\WIN311).
2. Install [Realtek](drivers/RTL8139/README.md) and Microsoft TCP/IP-32 3.11b. DHCP enabled; SMB client worked. Disable File Sharing and Print Sharing in Network Setup; final SYSTEM.INI has FileSharing=No, PrintSharing=No, EnableSharing=No.
3. Install [S3 Trio64/32 1.70.04](drivers/S3/README.md), 800×600, 64K colours, small fonts.
4. Install [Creative SBBASIC](drivers/SB/README.md) from DOS, targeting C:\SB16 and C:\WINDOWS; keep native Windows audio drivers, use UNISOUND for DOS init. Windows sound verified.
5. Install Logitech PS/2 Windows mouse driver; no DOS CuteMouse by choice. Apply [startup profiles](config/README.md) after installers finish.
6. Configure [patched Ontrack and VCACHE](storage.md#32-bit-windows-disk-and-file-access). Permanent ~50 MiB swapfile on C: (SYSTEM.INI 51440 KB; active UI 51408 KB); disk and file access enabled for C:/D:, 4096 KB file cache.

![Final Windows virtual memory and active disk/file access](photos/windows/fresh-build-storage.jpeg)

[Windows photo gallery](photos/windows/README.md) · [WinBench results](benchmarks.md).

[Final Windows exports](config/windows/README.md) are reference settings after normal driver installation. Do not overwrite with historical [Micro House INIs](archive/config/windows-microhouse/README.md). No PWL or swapfile is bundled. WIN.INI comes from the preceding export; CONTROL.INI not supplied.
