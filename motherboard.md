# Motherboard and BIOS

## Identification

Lucky Star LS-P54CE Rev F (serial 4219644), Award Modular BIOS v4.51PG, F06 release 12 August 1996; setup ID 2A59GL1C; POST ID `08/12/96-i430VX,UMC8669-2A59GL1CC-00`. Award Plug and Play BIOS Extension v1.0A. Intel Pentium P54C, reported marking PCPU3V90 SZ995, running 75 MHz (POST PENTIUM-S, co-processor installed). Intel i430VX, 16 MB via 2×8 MB LG Semicon 60 ns EDO, POST reports EDO rows 2 and 3, no SDRAM. 256 KB onboard L2, POST identifies Pipelined Burst; no COAST fitted. Memtest86+ v4.10 reported Pentium 74.5 MHz, 16 MB and seven completed passes with zero errors; it did not identify L2, so independent cache performance and jumper verification remain optional.

## Board, CPU and memory photographs

![Lucky Star LS-P54CE component side](photos/motherboard/board-top.webp)

| Identification | Observed |
|---|---|
| Board | LS-P54CE Rev F, serial 4219644 |
| Chipset | Intel i430VX; UMC8669 BIOS identification |
| CPU | Pentium P54C, PCPU3V90 SZ995; configured and detected at 75 MHz |
| RAM | 2 × 8 MB LG Semicon EDO, 60 ns |
| Cache | 256 KB pipelined burst reported at POST, no COAST module |
| Battery | CR2032, 3 V cell visible |

![CPU marking and surrounding jumper area](photos/motherboard/cpu-chipset-jumpers.webp)

![LG Semicon EDO SIMMs](photos/motherboard/lg-edo-simms.webp)

[Board underside](photos/motherboard/board-underside.webp) · [Serial label](photos/motherboard/serial-4219644.webp) · [Installed cooler](photos/motherboard/cpu-cooler-installed.jpeg). See the [complete motherboard gallery](photos/motherboard/README.md) and [final BIOS and POST photographs](photos/bios/README.md).

[Board settings reference](https://www.elhvb.com/webhq/models/pentium/lsp54cef.htm) (reference from original handover; verify actual revision before changing jumpers).

## Final Award BIOS settings — 31 December 2026

Transcribed from the owner's final screenshots; supersedes the earlier pre-reinstall baseline. These are the observed settings, not proposed optimisations. Replicate them when restoring the known-good build.

### Standard CMOS Setup

[Photograph](photos/bios/standard-cmos.webp)

| Setting | Value |
|---|---|
| Primary master | Auto / AUTO mode |
| Primary slave | Auto / AUTO mode |
| Secondary master and slave | None |
| Size / cylinders / heads / precomp / landing zone / sectors | 0 in setup for all entries; automatic detection at POST |
| Drive A | 1.44M, 3.5 in. |
| Drive B | 1.2M, 5.25 in. |
| Video | EGA/VGA |
| Halt On | All Errors |
| Base / extended / other / total memory | 640K / 15360K / 384K / 16384K |

### BIOS Features Setup

[Photograph](photos/bios/bios-features.webp)

| Setting | Value |
|---|---|
| Virus Warning | Disabled |
| CPU Internal Cache | Enabled |
| External Cache | Enabled |
| Quick Power On Self Test | Enabled |
| Boot Sequence | A,C |
| Swap Floppy Drive | Disabled |
| Boot Up Floppy Seek | Enabled |
| Boot Up NumLock Status | On |
| Boot Up System Speed | High |
| Gate A20 Option | Fast |
| Typematic Rate Setting | Disabled |
| Typematic Rate (Chars/Sec) | 6 |
| Typematic Delay (Msec) | 250 |
| Security Option | Setup |
| PS/2 mouse function control | Enabled |
| PCI/VGA Palette Snoop | Disabled |
| OS Select For DRAM >64MB | Non-OS2 |
| Video BIOS Shadow | Enabled |
| C8000-CBFFF, CC000-CFFFF, D0000-D3FFF, D4000-D7FFF, D8000-DBFFF, DC000-DFFFF shadows | Disabled |

### Chipset Features Setup

[Photograph](photos/bios/chipset-features.webp)

| Setting | Value |
|---|---|
| Auto Configuration | Disabled |
| DRAM RAS# Precharge Time | 4 |
| DRAM R/W Leadoff Timing | 7 |
| Fast RAS To CAS Delay | 3 |
| DRAM Read Burst (EDO/FP) | x444/x444 |
| DRAM Write Burst Timing | x444 |
| Fast MA to RAS# Delay CLK | 2 |
| Fast EDO Path Select | Disabled |
| Refresh RAS# Assertion | 4 Clks |
| ISA Bus Clock | PCICLK/4 |
| System BIOS Cacheable | Disabled |
| Video BIOS Cacheable | Disabled |
| 8 Bit I/O Recovery Time | 8 |
| 16 Bit I/O Recovery Time | 4 |
| Memory Hole At 15M-16M | Disabled |
| Peer Concurrency | Disabled |

### Power Management Setup

[Photograph](photos/bios/power-management.webp)

| Setting | Value |
|---|---|
| Power Management | Disable |
| PM Control by APM | Yes |
| Video Off Method | V/H SYNC+Blank |
| MODEM Use IRQ | NA |
| Doze / Standby / Suspend / HDD Power Down | Disable |
| Wake Up Events In Doze & Standby: IRQ3, IRQ4, IRQ8, IRQ12 | ON |
| Power Down & Resume Events: IRQ3, IRQ4, IRQ14 | ON |
| Power Down & Resume Events: IRQ5, IRQ6, IRQ7, IRQ8, IRQ9, IRQ10, IRQ11, IRQ12, IRQ13, IRQ15 | OFF |

The event flags are recorded as displayed even though global power management is disabled.

### PnP/PCI Configuration

[Photograph](photos/bios/pnp-pci.webp)

| Setting | Value |
|---|---|
| PNP OS Installed | No |
| Resources Controlled By | Manual |
| Reset Configuration Data | Disabled |
| IRQ 3, 4, 5, 14 | Legacy ISA |
| IRQ 7, 9, 10, 11, 12, 15 | PCI/ISA PnP |
| DMA 1, 5 | Legacy ISA |
| DMA 0, 3, 6, 7 | PCI/ISA PnP |
| PCI IRQ Actived By | Level |
| PCI IDE IRQ Map To | PCI-AUTO |
| Primary IDE INT# | A |
| Secondary IDE INT# | B |
| Used MEM base addr | N/A |

Sound resources verified by Creative DIAGNOSE: I/O 220h, IRQ 5, low DMA 1, high DMA 5, MPU-401 330h. The reservations above are not themselves proof of actual assignment; PCI assignments below are observed at POST.

### Integrated Peripherals

[Photograph](photos/bios/integrated-peripherals.webp)

| Setting | Value |
|---|---|
| IDE HDD Block Mode | Enabled |
| IDE Primary Master / Slave PIO | Auto / Auto |
| IDE Secondary Master / Slave PIO | Auto / Auto |
| On-Chip Primary PCI IDE | Enabled |
| On-Chip Secondary PCI IDE | Enabled |
| PCI Slot IDE 2nd Channel | Enabled |
| USB Controller | Disabled |
| Onboard FDD Controller | Enabled |
| Onboard Serial Port 1 / 2 | Auto / Auto |
| Infra Red (IR) Function | Disabled |
| Onboard Parallel Port | Auto |
| Onboard Parallel Mode | SPP |
| IR Transfer Mode | Half-Dup |

## Final POST configuration

[Drive detection](photos/bios/post-drive-detection.webp) · [Configuration and PCI listing](photos/bios/post-pci-summary.webp)

| Detected item | POST result |
|---|---|
| CPU | PENTIUM-S, 75 MHz, co-processor installed |
| Memory | 640K base, 15360K extended |
| Cache | 256K, Pipelined Burst L2 |
| EDO DRAM rows | 2, 3 |
| SDRAM rows | None |
| Primary master | FUJITSU MPE3064AT, LBA, Mode 4, 6488MB |
| Primary slave | LTN526, CDROM, Mode 4 |
| Secondary master / slave | None / None |
| Floppy A / B | 1.44M 3.5 in. / 1.2M 5.25 in. |
| Display | EGA/VGA |
| Serial ports | 3F8h, 2F8h |
| Parallel port | 378h |

| Bus | Device (decimal as displayed) | Function | Vendor:device (hex) | Class | IRQ |
|---|---|---|---|---|---|
| 0 | 7 | 1 | 8086:7010 | IDE controller | 14 |
| 0 | 13 | 0 | 10EC:8139 | Network controller | 11 |
| 0 | 17 | 0 | 5333:8811 | Display controller | 10 |

The detected disk capacity is now documented, but the exact partition table, translated CHS geometry, remaining unallocated capacity, NIC hardware I/O base and PS/2 IRQ use are not established by these screens. Preserve LBA autodetection rather than manually entering geometry.

![Final POST summary and detected PCI resources](photos/bios/post-pci-summary.webp)

## Turbo

See [front-panel wiring and benchmark](front-panel.md). Landmark 6.00 CPU identification and frequency estimate are unreliable for this Pentium; do not treat the displayed 106 MHz or relative benchmark MHz as actual CPU frequency. No measurable speed difference between High/Low or switch states in the test.
