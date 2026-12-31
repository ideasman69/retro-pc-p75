# Storage

![Fujitsu MPE3064AT-FL manufacturer label](photos/case-drives/fujitsu-label.webp)

[Drive PCB](photos/case-drives/fujitsu-pcb.jpeg) · [Connectors](photos/case-drives/fujitsu-connectors.webp) · [Case and drives gallery](photos/case-drives/README.md).

Fujitsu MPE3064AT-FL IDE hard disk, nominal 6.48 GB. Owner observed a primary approximately 2 GB partition (C:) and secondary approximately 2 GB partition (D:). D: previously contained drivers and software and is being retained as an installation-source repository. Final POST confirms the Fujitsu as primary master, LBA, Mode 4, 6488MB, and the Lite-On LTN526 CD-ROM as primary slave, Mode 4. Both primary positions are set to Auto; IDE HDD Block Mode is enabled. Remaining disk space, exact partition sizes, partition table and translated CHS geometry require separate verification. See [final BIOS settings](motherboard.md).

| Drive | Role |
|---|---|
| A: | 3.5-inch floppy |
| B: | 5.25-inch floppy |
| C: | DOS, WFW, installed programs |
| D: | Driver/install sources, currently D:\DRIVERS |
| E: | ATAPI CD-ROM |

Final startup uses D:\DRIVERS for hardware drivers and D:\SOFTWARE\MTCP for networking. WIN.INI records installation source D:\SOFTWARE\WIN311. Do not import the 386's disk overlay or its geometry.

CD driver VIDE-CDD.SYS v2.14 (1998-02-17) discovers ATAPI unit 0 on port 1F0h as primary slave, per boot screen. Earlier boot showed SHSUCDX.COM v3.09 (2022-09-02) assigning MSCD001 to E: and CD reading verified. Current owner-supplied package is v3.10 (2026-12-13); verify after the new boot. Older binary retained in archive. Restore config preserves paths; LH SHSUCDX /C loads high before SMARTDRV so CD caching is detected. SMARTDRV /X 2048 128 disables its write caching; screenshot confirms 2,097,152 bytes DOS, 131,072 Windows. A: through E: read cache yes, write cache no. VCACHE is separate and may cache writes independently.

## 32-bit Windows disk and file access
Built-in FastDisk initially unavailable. Micro House v7.02C2 installer / MH32BIT.386 v7.07 runtime failed compatibility on BIOS drive 80h, error 0A (incorrect cylinder count in Drive Parameter Table). Do not force it or change disk geometry to satisfy it.

[Patched ONTRACKW.386](drivers/ONTRACK/README.md) subsequently enabled 32-bit disk access; original floppy and driver preserved. No known DDO required on P75. Do not run overlay/MBR/partition tools. Final [SYSTEM.INI export](config/windows/SYSTEM.INI) confirms the Ontrack driver and file-cache settings; the following procedure reproduces them via Windows Setup and Control Panel.

1. Before testing, make and verify a full physical-disk image; preferably test a clone. Record current BIOS geometry and partition table. Do not repartition a working disk to enable FastDisk.
2. Exit Windows. Back up C:\WINDOWS\SYSTEM.INI as SYSTEM.PRE. Copy drivers/ONTRACK/patched/ONTRACKW.386 into C:\WINDOWS as ONTRACKW.386.
3. In SYSTEM.INI [386Enh], ensure device=*int13 and device=ontrackw.386 appear once. Disable/remove any existing device=*wdctrl or MH32BIT.386 entry; leave unrelated VxDs intact. Start with 32BitDiskAccess=off; enable via Control Panel > 386 Enhanced > Virtual Memory > Change. If unavailable, stop and inspect; do not force unrelated changes.
4. Select permanent swapfile on C:, target approximately 50 MiB (final SYSTEM.INI PermSwapSizeK=51440; actual UI reports 51408 KB). The earlier benchmark used 20480 KB requested / 20475 KB displayed. Enable 32-bit Disk Access; leave file access off. Restart, verify actual status "Using 32-bit Disk Access". Owner observed that switching to temporary swap (53248 KB) reverted status to Using MS-DOS; permanent with disk access off displayed Using BIOS.
5. Enable Use 32-Bit File Access; set cache 4096 KB. Restart and verify active 32-Bit file access for C: and D: plus 32-bit Disk Access. 4096 KB is selected for restore after 2048 KB comparison. See [benchmarks](benchmarks.md).
6. Verify writes/readback on C: and D: against independent known originals after a clean exit/reboot, and run DOS ScanDisk on both without accepting unexpected repairs. SMARTDRV /X does not disable VCACHE write caching. Cleanly exit Windows before shutdown. If suspected corruption, stop and use verified image. To bypass 32-bit disk access temporarily, WIN /D:F; to disable file access, WIN /D:C. Alternatively restore SYSTEM.PRE from DOS. Compatibility bypass is not proof of safe disk writes.

| Target | Value |
|---|---|
| Disk access | Patched Ontrack, enabled |
| File access | 32-bit C: and D: |
| Swapfile | C: permanent, 51440 KB INI / 51408 KB displayed |
| VCACHE | 4096 KB (selected after comparison) |
| SMARTDrive | /X 2048 128, read cache only |

## Backups

Full physical-disk image created 30 December 2026; owner supplied computed MD5 and SHA-1. See [image record](archive/image-record.md). Explicit independent verification result and restore test were not supplied. C: and D: full ScanDisk including surface scan found no problems. Retain all image segments and report outside Git; do not change geometry or partition layout on stable installation.
