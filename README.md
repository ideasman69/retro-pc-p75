# Retro PC — Pentium 75

**Build:** P75 / DOS 6.22 / Windows for Workgroups 3.11  
**Status:** Final stable build — 30 December 2026; fresh install tested, ScanDisk clean, full image acquired (computed hashes recorded)  
**Repository:** Standalone, private restoration project. The completed AMD 386DX-40 project remains separate.

A practical mid-1990s desktop for Windows 3.11 and DOS games, built with period hardware from the owner's collection. Keep the original machine's character, retain both floppy formats, use working PS/2 input and network file transfer, and standardise the startup experience with the 386.

## Installed hardware

The table records the owner's identified components, not the earlier candidate shortlist. See the [installed hardware photo gallery](photos/hardware/README.md) for original photographs, component markings, serial labels, connectors and PCB views.

| Component | Installed |
|---|---|
| Motherboard | Lucky Star LS-P54CE Rev F; S/N 4219644; Award BIOS F06 (12 Aug 1996) |
| CPU | Intel Pentium P54C, 75 MHz; marking PCPU3V90 SZ995 |
| Memory | 16 MB (2 × 8 MB LG Semicon 60 ns EDO SIMMs) |
| L2 cache | 256 KB onboard Pipelined Burst (confirmed by POST); no COAST module |
| Video | Diamond Stealth 64 DRAM T PCI B1, S3 Trio64 86C764X, 2 MB DRAM |
| Sound | Creative CT2900 ViBRA 16S ISA; Yamaha YMF289B-S |
| Ethernet | Surecom EP-320X-R PCI, Realtek RTL8139C |
| Hard disk | Fujitsu MPE3064AT-FL, 6.48 GB nominal |
| Optical | Lite-On LTN-526 IDE, 52× |
| A: | Mitsubishi MF355C-88UF, 3.5-inch 1.44 MB |
| B: | TEAC FD-55GFR 149-U, 5.25-inch 1.2 MB |
| PSU | Seventeam ST-230WHF 230 W |
| Case | Total Peripherals Baby AT desktop, turbo/reset/keylock |
| Display | BenQ FP91G+ LCD (used in test photos) |

## State at this checkpoint

- DOS and WFW 3.11 freshly installed. WFW starts normally, Realtek SMB access works, S3 800×600 / 64K colours / small fonts works.
- Creative SBBASIC installed; WAV, MIDI, startup sound and 8-/16-bit DIAGNOSE tests passed. Doom and Duke3D sound/music passed earlier. Jill initially had intermittent effects with both initializers; owner subsequently reports Doom and Jill sound/music working. Longer-play regression remains useful.
- Both floppy drive assignments confirmed; CD-ROM reads correctly as E:.
- C: and D: each approximately 2 GB; D: retained for source/install files. The remaining nominal disk capacity is not yet accounted for.
- Previous Creative DOS startup baseline recorded at 574 KB free conventional memory (573 KB largest executable). All three EMM386/UNISOUND profiles achieved 614K conventional free. Windows networking/sound, mTCP DHCP and FTPSRV working.
- Actual P75 driver packages and mTCP tree received; S3 1.70.04, SBBASIC, Realtek, UNISOUND and SHSUCDX v3.10 are now included. The live mTCP configuration and FTP files are trackable in this private repository by explicit owner request.
- Front-panel switch/LED tracing completed; turbo indicator responds, but no measured speed change. No need to repair this for normal use.

- Memtest86+ v4.10: seven completed passes, zero errors (1:49:02).
- Patched Ontrack disk and file access on C: and D: confirmed. 4096 KB VCACHE scored 181,553 (+125.7% vs revised BIOS baseline); 2048 KB comparison scored 127,901. Select 4096 KB for fresh restore.
- Exact fresh-build startup exports: SMARTDRV /X 2048 128, SHSUCDX /C high before SMARTDRV, LH RTSPKT 0x60 in DOSNET; mTCP now D:\SOFTWARE\MTCP.
- Fresh Windows config: 32-bit disk/file access C: and D:, permanent swapfile ~50 MiB (51,408 KB active), VCACHE 4096 KB; file/print sharing disabled.
- Full ScanDisk C: and D: (directory, FAT, file system, surface) clean. Owner reports Windows network/sound, DOS mTCP/FTP and DOS game audio working after fresh rebuild.
- Full image acquired; see [image record](archive/image-record.md) for exact name and computed hashes. Explicit verification result not supplied.
- Binary mode recommended in Beyond Compare; active mTCP config adds FTPSRV_CLOBBER_FILES true (post-export recommendation).

## Documentation

- **[Fresh install and acceptance sequence](install.md)**
- [Disk benchmarks](benchmarks.md)

- [Motherboard, BIOS and resources](motherboard.md) · [Final BIOS and POST photographs](photos/bios/README.md)
- [Graphics](graphics.md)
- [Sound](sound.md)
- [Network](network.md) and [mTCP](mtcp.md)
- [Storage](storage.md), [case and drives](case-drives.md), [power](power.md)
- [Front-panel wiring](front-panel.md)
- [Hardware photo gallery](photos/hardware/README.md) and [diagnostic photo index](photos/README.md)
- [Windows installation](windows.md)
- [Startup configuration and restore instructions](config/README.md)
- [Driver inventory and provenance](drivers/README.md)
- [Validation record and next steps](validation.md)
- [Publication and privacy](PUBLICATION.md)

Final source archive, not a full disk image. Boot and Windows exports are captured, with WIN.INI from the preceding export. See [validation](validation.md) for results and remaining checks; see [change record](release-notes.md) for provenance and differences from previous checkpoint.
