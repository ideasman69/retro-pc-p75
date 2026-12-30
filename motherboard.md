# Motherboard and BIOS

## Identification

Lucky Star LS-P54CE Rev F (serial 4219644), Award F06, 12 August 1996; BIOS screen identifier 2A59GL1C. Intel Pentium P54C, reported marking PCPU3V90 SZ995, running 75 MHz. 16 MB via 2×8 MB LG Semicon 60 ns EDO; 256 KB onboard L2, no COAST fitted. Memtest86+ v4.10 reported Intel i430VX, Pentium 74.5 MHz, 16 MB and seven completed passes with zero errors. L2 reported unknown; independent cache and jumper verification remain outstanding.

[Motherboard and CPU photos](photos/hardware/motherboard/) · [Installed RAM photos](photos/hardware/memory/).

[Board settings reference](https://www.elhvb.com/webhq/models/pentium/lsp54cef.htm) (reference from original handover; verify actual revision before changing jumpers).

## Recorded Award BIOS settings

From owner photographs before the reinstall; values are an observed baseline, not independently verified final settings. The boot speed was temporarily changed to Low during turbo tests.

| Standard CMOS | Value |
|---|---|
| Primary master | Auto / AUTO mode; geometry fields zero in setup screenshot |
| Primary slave / secondary master / secondary slave | None in CMOS screen (ATAPI CD is separately detected by DOS driver) |
| Drive A | 1.44M, 3.5 in. |
| Drive B | 1.2M, 5.25 in. |
| Video | EGA/VGA |
| Halt | All errors |
| Base / extended / other / total memory | 640K / 15360K / 384K / 16384K |

| BIOS Features | Observed setting |
|---|---|
| Virus Warning | Disabled |
| CPU internal / external cache | Enabled / Enabled |
| Quick Power On Self Test | Enabled |
| Boot Sequence | C,A |
| Swap Floppy Drive | Disabled |
| Boot Up Floppy Seek | Enabled |
| NumLock | On |
| Boot Up System Speed | High (Low also tested) |
| Gate A20 | Fast |
| Typematic Rate Setting | Disabled |
| Security | Setup |
| PS/2 mouse function control | Enabled |
| PCI/VGA Palette Snoop | Disabled |
| OS Select for DRAM >64MB | Non-OS2 |
| Video BIOS Shadow | Enabled |
| C8000-CBFFF through DC000-DFFFF shadows | Disabled |

## PnP/PCI configuration and reservations

PnP OS Installed = No; resources controlled manually; Reset Configuration Data = Disabled. PCI IRQ activated by Level; PCI IDE IRQ Map To PCI-AUTO; primary IDE INT# A, secondary B; Used MEM base addr N/A.

| Resource | BIOS reservation |
|---|---|
| IRQ 3, 4, 5, 14 | Legacy ISA |
| IRQ 7, 9, 10, 11, 12, 15 | PCI/ISA PnP |
| DMA 1, 5 | Legacy ISA |
| DMA 0, 3, 6, 7 | PCI/ISA PnP |

Sound resources verified by Creative DIAGNOSE: I/O 220h, IRQ 5, low DMA 1, high DMA 5, MPU-401 330h. Exact NIC IRQ and I/O, serial/parallel assignments and PS/2 IRQ use have not been captured; reservation is not proof of actual assignment.

## Turbo

See [front-panel wiring and benchmark](front-panel.md). Landmark 6.00 CPU identification and frequency estimate are unreliable for this Pentium; do not treat the displayed 106 MHz or relative benchmark MHz as actual CPU frequency. No measurable speed difference between High/Low or switch states in the test.
