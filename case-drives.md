# Case and drives

## Case — Total Peripherals Baby AT

Beige desktop case with front-panel turbo/reset/keylock control and LEDs. See [detailed front-panel wiring](front-panel.md) for labelled PCB connections and turbo testing.

### Completed machine — 31 December 2026

![Completed P75 front](photos/case-drives/case-completed-front.webp)

The front shows the original Total Peripherals badge, status LEDs, turbo/reset controls and keylock; drive bays house the Lite-On CD-ROM, Mitsubishi 3.5-inch floppy and TEAC 5.25-inch floppy.

![Completed P75 rear](photos/case-drives/case-completed-rear.webp)

The rear shows the installed expansion-card brackets, external connectors and PSU. Connector presence alone does not establish functionality.

### Earlier case photographs

[Front before assembly](photos/case-drives/case-front.webp) · [Rear before assembly](photos/case-drives/case-rear.webp).

## Fixed disk — Fujitsu MPE3064AT-FL

Nominal 6.48 GB IDE disk; final POST detects 6488MB, LBA, PIO Mode 4, primary master. C: and D: approximately 2 GB each; exact partition table and rest of capacity not established. See [storage](storage.md) for disk access, partitions, backup and restore.

| Label field | Value |
|---|---|
| Model / ID | MPE3064AT-FL / YFIN |
| Part no. | CA05367-B82200FL |
| Serial | 01008373 |
| Manufacture | January 2000, Thailand |
| Rated DC current | 12 V 0.40 A; 5 V 0.67 A |
| Label CHS | 13410 / 15 / 63 (manufacturer label, **not** BIOS translated geometry) |

![Fujitsu hard disk label and jumper diagram](photos/case-drives/fujitsu-label.webp)

[Controller PCB](photos/case-drives/fujitsu-pcb.jpeg) · [IDE and power connectors](photos/case-drives/fujitsu-connectors.webp).

## Optical — Lite-On LTN-526 (E:)

52× IDE ATAPI CD-ROM, primary slave, Mode 4 at POST. Data CD reads confirmed. CD audio analog path and playback remain unverified.

Label: serial 301226002939, manufactured June 2002 in China; rated 5 V 1.0 A / 12 V 1.5 A.

![Lite-On model label](photos/case-drives/lite-on-label.jpeg)

[Front face](photos/case-drives/lite-on-front.webp) · [Rear connectors](photos/case-drives/lite-on-rear.webp).

## Floppy A: — Mitsubishi MF355C-88UF

3.5-inch 1.44 MB, installed in a mounting adapter. Usually attached after the twist in a standard PC floppy cable.

![Mitsubishi floppy label and connectors](photos/case-drives/mitsubishi-mf355c-label-connectors.webp)

[Underside and PCB](photos/case-drives/mitsubishi-mf355c-underside.webp).

## Floppy B: — TEAC FD-55GFR 149-U

5.25-inch 1.2 MB, usually before the cable twist.

Label: part 19307351-49, serial TD A814712 (as marked), made in Japan; rated +12 V 1.0 A and +5 V 1.0 A.

![TEAC 5.25-inch mechanism and front](photos/case-drives/teac-fd55gfr-front.webp)

![TEAC model label and connectors](photos/case-drives/teac-fd55gfr-label.webp)

[Mechanism top](photos/case-drives/teac-fd55gfr-mechanism.jpeg) · [Motor and underside PCB](photos/case-drives/teac-fd55gfr-underside.jpeg).

Both drive selections and BIOS assignments confirmed by owner; Swap Floppy Drive disabled. A full read/write test with expendable media on each drive remains to be recorded.

## Input and related hardware

PS/2 mouse works in Windows; no DOS mouse driver by owner choice; CuteMouse omitted. See [power](power.md) for the PSU and [motherboard](motherboard.md) for the final BIOS.

[Complete case and drives gallery](photos/case-drives/README.md) · [Front-panel PCB gallery](photos/case-drives/front-panel/README.md).
