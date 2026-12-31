# Retro PC — Pentium 75

**MS-DOS 6.22 · Windows for Workgroups 3.11**

**Status:** Final stable build, 30 December 2026; final BIOS documented 31 December 2026.  
**Project:** Private, standalone restoration archive, alongside the completed AMD 386DX-40 project.

A practical mid-1990s desktop for Windows 3.11 and DOS games, assembled from period hardware in the owner's collection. Both floppy formats are retained, PS/2 input works in Windows, and network file transfer and DOS boot profiles follow the same conventions as the 386.

| | |
|---|---|
| [![Completed P75 front](photos/case-drives/case-completed-front.webp)](case-drives.md) | [![Completed P75 rear](photos/case-drives/case-completed-rear.webp)](case-drives.md) |
| Completed machine — front | Completed machine — rear |

[Installed motherboard photograph](photos/motherboard/board-top.webp) · [Earlier case photographs](photos/case-drives/README.md)

## Installed hardware

| Component | Installed hardware | Documentation |
|---|---|---|
| Motherboard | Lucky Star LS-P54CE Rev F; serial 4219644; Intel i430VX, Award F06 (12 Aug 1996) | [Motherboard / BIOS](motherboard.md) |
| CPU | Intel Pentium P54C, PCPU3V90 SZ995, configured at 75 MHz | [CPU and board](motherboard.md) |
| Memory | 16 MB, 2 × 8 MB LG Semicon 60 ns EDO SIMMs | [RAM](photos/motherboard/README.md) |
| L2 cache | 256 KB pipelined burst, POST-confirmed; no COAST module | [Motherboard](motherboard.md) |
| Graphics | Diamond Stealth 64 DRAM T PCI B1, S3 Trio64 86C764X, 2 MB | [Graphics](graphics.md) |
| Sound | Creative CT2900 ViBRA 16S ISA, Yamaha YMF289B-S | [Sound](sound.md) |
| Network | Surecom EP-320X-R PCI, Realtek RTL8139C | [Network](network.md) |
| Hard disk | Fujitsu MPE3064AT-FL, 6.48 GB nominal | [Storage](storage.md) |
| Optical (E:) | Lite-On LTN-526 IDE, 52× | [Case and drives](case-drives.md) |
| Floppy A: | Mitsubishi MF355C-88UF, 3.5-inch 1.44 MB | [Case and drives](case-drives.md) |
| Floppy B: | TEAC FD-55GFR 149-U, 5.25-inch 1.2 MB | [Case and drives](case-drives.md) |
| PSU | Seventeam ST-230WHF, 230 W | [Power](power.md) |
| Case | Total Peripherals Baby AT desktop, turbo/reset/keylock | [Case](case-drives.md), [wiring](front-panel.md) |
| Display | BenQ FP91G+ LCD used in test photographs | [Graphics](graphics.md) |

See the [component and evidence galleries](photos/README.md) for the original owner-supplied photographs, detailed markings and connector views.

## Final firmware and storage baseline

- Award Modular BIOS v4.51PG, F06, setup ID 2A59GL1C; boot sequence A,C; internal/external cache enabled.
- 75 MHz Pentium-S, 16 MB EDO (rows 2 and 3), 256 KB pipelined burst cache reported by POST.
- Primary master Fujitsu 6488MB LBA Mode 4; primary slave LTN526 CD-ROM Mode 4. Both Auto in CMOS. No secondary drives.
- PCI IRQs: IDE 14, NIC 11, S3 10. Sound uses A220 I5 D1 H5 P330 T6; IRQ 5 and DMA 1/5 reserved as Legacy ISA.
- C: system and D: driver/install sources, approximately 2 GB each; exact partition geometry and remaining capacity unrecorded. E: CD-ROM.

[All final BIOS settings and PCI resources](motherboard.md) · [BIOS / POST photographs](photos/bios/README.md).

## Software and boot profiles

| Profile | Purpose |
|---|---|
| WFW | Default after 10 seconds; native Windows network stack via NET START; run WIN manually |
| DOSNET | Realtek RTSPKT at software interrupt 60h, mTCP DHCP and manual FTPSRV |
| GAMING | No network stack; CD, cache and sound available for DOS games |

Common startup: HIMEM, EMM386 NOEMS, DOS=HIGH,UMB, UNISOUND, high-loaded SHSUCDX /C **before** SMARTDRV /X 2048 128. No DOS mouse TSR. Driver paths are D:\DRIVERS, mTCP is D:\SOFTWARE\MTCP. Windows retains Creative native SBBASIC drivers and S3 1.70.04 at 800×600, 64K colours, small fonts. Realtek NDIS and TCP/IP-32 3.11b work with Windows sharing disabled.

[Startup files and deployment](config/README.md) · [Windows](windows.md) · [mTCP](mtcp.md).

## Findings and decisions

| Finding | Final approach |
|---|---|
| Conventional memory | Creative baseline 574K free; all three optimized profiles measured 614K before final SMARTDrive size/order changes |
| Sound | UNISOUND 0.82a in DOS; Creative native Windows drivers. Doom and Jill sound/music confirmed; Duke3D passed earlier. Earlier intermittent Jill effects merit longer regression testing |
| Turbo | LED responds but no measured speed change; keep wiring documented |
| FastDisk | Micro House failed compatibility (0A); patched ONTRACKW.386 works. No known overlay required on the P75; do not install one or alter geometry |
| Windows file access | 32-bit on C: and D:, 4096 KB VCACHE; permanent swapfile on C: (51,408 KB active, approximately 50 MiB) |
| WinBench 3.1 | Revised BIOS baseline 80,424; disk-only 81,185; disk + file + 4 MiB cache 181,553 (+125.7%); 2 MiB comparison 127,901 |
| SMARTDrive | 2048 KB DOS / 128 KB Windows; read cache only, load after CD redirector |
| FTP | Use binary transfers in Beyond Compare. FTPSRV_CLOBBER_FILES true added after export; overwrite retest pending |

[Disk configuration](storage.md) · [Benchmark results and source data](benchmarks.md) · [Validation details](validation.md).

## Final validation and image

- Fresh reinstall: Windows networking and sound, DOS networking/FTP and DOS game audio working.
- Memtest86+ v4.10: **7 completed passes, zero errors** in 1:49:02.
- Full ScanDisk on C: and D: directory structure, FAT, file system and surface scan: **no problems**.
- Full disk image acquired; computed hashes supplied by owner.

| Image record | Value |
|---|---|
| Filename | `retrop75-2026-12-30-final-stable.001` |
| MD5 | `8c763cfd449ac0e3735ab551673e1f5e` |
| SHA-1 | `804529092f7dbe7da46dab0974af2165d2cecf19` |

Independent image verification/restore, Windows cross-volume binary copy/readback, and final FTP overwrite retest have not been separately reported. No blocking failure is reported; see [validation checklist](validation.md) and [image record](archive/image-record.md). Full image segments are kept outside Git.

## Repository layout

| Location | Purpose |
|---|---|
| [install.md](install.md) | **Start here for a fresh build**; ordered installation and acceptance checks |
| [Hardware documentation](#installed-hardware) | Component identification, BIOS, connections and setup |
| [config/](config/README.md) | Active DOS startup and final Windows exports (WIN.INI from preceding export) |
| [drivers/](drivers/README.md) | Actual supplied driver packages, original/patched Ontrack driver separated |
| [MTCP/](MTCP/README.md) | Runtime DOS network tree; private config and FTP password intentionally retained |
| [media/](media/README.md) | Original Ontrack floppy image; not an instruction to install a DDO |
| [photos/](photos/README.md) | Component-oriented galleries and diagnostics |
| [benchmarks.md](benchmarks.md) / [CSV](benchmarks.csv) | Historical WinBench measurements |
| [archive/](archive/README.md) | Historical snapshots, image record, provenance and checksums; not active install payload |
| [release-notes.md](release-notes.md) | Change record, previous checkpoints and 386 carry-over |
| [PUBLICATION.md](PUBLICATION.md) | Private repository handling and publication cautions |

This is a source/restore reference archive, **not a bootable full disk image**. Owner-held DOS and Windows media are separate. The stable hardware and software settings are unchanged in the 31 December documentation reorganisation.
