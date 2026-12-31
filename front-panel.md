# P75 — Total Peripherals AT desktop front-panel wiring
**Inspection date:** 28 December 2026  
**System:** Lucky Star LS-P54CE Rev F, Award BIOS F06 (12 August 1996), Pentium at 75 MHz  
**Status:** Owner-traced connector functions; individual LED pin polarities and harness-to-motherboard pin assignments are not yet verified.

## PCB orientation and connector layout

Viewed from the component side (switches and LEDs facing the observer), with the upper edge at the top. The pin headers project from the reverse side.

```text
LEFT HEADER (4 positions)           RIGHT HEADER (11 positions)
[ JP7 ][ JP6 ]                      [ JP5 ][ JP4 ][ JP3 ][  JP2  ][ JP1 ]
  o o    o o                          o o    o o    o o    o o o    o o
 TURBO  RESET                       UNKNOWN LOCK   POWER  TURBO     HDD
  SW2    SW1                               LED?    LED4   LED1      LED3
```

The reverse-side view is mirrored. Connector labels above are PCB designators, not official signal or pin numbering.

## Connector inventory

| Header | Physical positions | Owner-traced connection | Harness wire colours | Notes |
|---|---:|---|---|---|
| JP1 | 2 | LED3 — HDD activity, red | Red / black | Two wires/traces. Polarity unverified. |
| JP2 | 3 | LED1 — turbo, clear/milky package | Grey / black / yellow | Confirmed red/green dual-colour LED; black is shared, grey selects green, yellow selects red. Common anode/cathode polarity unverified. |
| JP3 | 2 | LED4 — power, green | Green / black | Two wires/traces. Polarity unverified. |
| JP4 | 2 | LED2 — keyboard lock, yellow, with apparent connection to LED4 | Blue / black | One routed connection suspected; possible shared supply or return with power LED. Exact circuit and other pin unknown. |
| JP5 | 2 | No apparent destination | Not reported | Possibly unused. Do not assume electrically unconnected until tested. |
| JP6 | 2 | SW1 — reset (blue actuator) | Brown / black | Two wires/traces; expected momentary contact. |
| JP7 | 2 | SW2 — turbo (white actuator) | Orange / black | Two wires/traces; latching contact, closed when pressed in and open when pressed out. |

Wire colours are owner-reported combinations, not verified pin order or polarity. Do not infer that black is ground on every header.

## Separate front-panel wiring (bypasses PCB)

| Function | Harness wire colours | Notes |
|---|---|---|
| PC speaker | White / blue | Independent two-wire connection; polarity and motherboard pin assignment unverified. |
| Mechanical keylock switch | White / black | Independent two-wire connection; distinct from JP4 keylock LED (blue / black). |

## Mechanical keylock

The separate two-position tubular key switch is visible behind the bezel; its black/white wire pair is distinct from the JP4 indicator harness.

| Key position | Continuity | Expected function |
|---|---|---|
| Left | Open (owner measured) | Keyboard unlocked (not functionally verified) |
| Right | Not tested | Keyboard locked if the contact closes (not verified) |

The switch-to-motherboard mapping and yellow LED response remain unverified.

## Turbo switch and LED investigation

SW2 has six solder terminals, likely a DPDT latching switch. Only two terminals (adjacent pads in one row) visibly route to JP7. The remaining contacts are apparently unused by the PCB; their internal switching arrangement has not been verified.

| Switch state | Measured continuity | Turbo LED |
|---|---|---|
| Connected, button pressed in | Closed | Off |
| Connected, button pressed out | Open (continuity mode) | On |
| Switch cable unplugged from motherboard, LED still connected | Open circuit | Off |

An actual open switch should normally be equivalent to a disconnected switch. The earlier disconnected-cable LED observation remains unexplained; later voltage measurements establish the motherboard's indicator response.

### Motherboard turbo LED output

| Turbo switch header state | Voltage across turbo LED header |
|---|---|
| Closed / shorted | No output reported |
| Open | Approximately 2 V |

The motherboard therefore responds to the turbo switch at the indicator output, although the benchmark has not shown a speed change. Measurement load and voltage polarity were not specified.

### JP2 dual-colour LED

| Wire pair | Observed colour |
|---|---|
| Black / grey | Green |
| Yellow / black | Red |

Black is the common connection. Whether it is a common anode or common cathode has not yet been established. The motherboard's on/off output does not by itself demonstrate an independently driven red/green status indication.

### Performance tests

Landmark System Speed Test v6.00 showed no measurable change when toggling the front-panel turbo button or directly shorting the motherboard turbo switch header.

| Boot Up System Speed | CPU score | FPU score | Video (characters/ms) |
|---|---:|---:|---:|
| High | 777.46 | 1259.60 | 20062.04 |
| Low | 777.48 | 1259.60 | 20062.04 |

Landmark misidentifies this Pentium and S3 video card; these are relative performance scores, not actual CPU frequencies.

**Conclusion:** Switch continuity and LED operation observed; CPU slowdown not demonstrated. Whether slowdown hardware is implemented on this board is unknown. Retain normal high-speed operation for the baseline installation.

## Optional electrical verification

Perform continuity, resistance and diode-mode tests with all front-panel harnesses disconnected and the system unplugged. Do not guess header polarity or apply an unregulated supply directly to an LED.

- JP2: red and green junctions and shared black wire confirmed. Verify polarity in diode mode: red meter probe on black for both junctions indicates common anode; black meter probe on black for both indicates common cathode (assuming conventional meter diode-test polarity). Record forward voltages and physical pin orientation.
- JP4: trace each pin to both LED2 and LED4 terminals; establish whether the LEDs share a supply or return. Distinguish direct continuity from conduction through an LED.
- JP5: verify both pins have no connectivity to other components before declaring them unused.
- JP7: confirm open-state resistance (OL) and isolation from JP2 with both switch positions.
- Map the harness-to-motherboard connector positions separately before making any wiring changes.

## Photographic references

Original owner-supplied photographs from the 28 December 2026 P75 build conversation (included below):
![Front-panel PCB](photos/case-drives/front-panel/pcb-front.jpeg)

[Complete front-panel photo gallery](photos/case-drives/front-panel/README.md).

- [pcb-front.jpeg](photos/case-drives/front-panel/pcb-front.jpeg) (original IMG_82F1F2BA-80BF-480E-9014-73713C378E68.jpeg) — PCB front.
- [pcb-front-alternate.jpeg](photos/case-drives/front-panel/pcb-front-alternate.jpeg) (original IMG_1EA4BAFF-11EA-413A-A244-A77A198FEFA2.jpeg) — PCB front, alternate angle.
- [pcb-rear-harness.jpeg](photos/case-drives/front-panel/pcb-rear-harness.jpeg) (original IMG_2BCB56AD-ECB2-423C-8C54-F8A2C915FEDB.jpeg) — PCB rear with harnesses.
- [turbo-switch-traces.jpeg](photos/case-drives/front-panel/turbo-switch-traces.jpeg) (original IMG_1E4B8185-B96E-46D4-955D-C5033C65DF48.jpeg) — switch solder terminals and traces.
- [jp1-jp5-labels.jpeg](photos/case-drives/front-panel/jp1-jp5-labels.jpeg) (original IMG_A8C3DD08-D0B5-4D04-A781-E3CD266625B0.jpeg) — JP1–JP5 labels.
- [jp1-jp5-rear.jpeg](photos/case-drives/front-panel/jp1-jp5-rear.jpeg) (original IMG_45A64960-9D59-4E8A-82AE-81FE7CCABC05.jpeg) — rear, 11-position header.
- [jp6-jp7-labels.jpeg](photos/case-drives/front-panel/jp6-jp7-labels.jpeg) (original IMG_E9421A88-E290-44BD-8703-D73B4DAC13B9.jpeg) — JP7/JP6 labels.
- [jp6-jp7-rear.jpeg](photos/case-drives/front-panel/jp6-jp7-rear.jpeg) (original IMG_6C65B1F5-9FD7-48A4-B4FA-38E41F37E3CD.jpeg) — rear, four-position header.

- [keylock-left.jpeg](photos/case-drives/front-panel/keylock-left.jpeg) (original IMG_FB724267-781F-46D9-8F65-A4126FD7E4C9.jpeg) — keylock face, left position.

This document is intended for inclusion in the eventual P75 build handover. It is a working wiring reference, not a complete electrical schematic.
