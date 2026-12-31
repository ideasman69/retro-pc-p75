# Sound — Creative CT2900

## Identification

| Field | Installed card |
|---|---|
| Manufacturer / model | Creative Sound Blaster 16 Value, CT2900 |
| Interface | ISA |
| Audio controller | ViBRA 16S CT2504-TCQ |
| FM synthesis | Yamaha YMF289B-S |
| Rear label | VIBRA 16SALT; FCC ID IBACT-V16SALT |
| Serial | S 2900 6 2 0011686 (as printed) |

![CT2900 component side, ViBRA and Yamaha chips](photos/sound/ct2900-component-side.webp)

![CT2900 solder side and model label](photos/sound/ct2900-solder-side.webp)

[Audio/gameport bracket](photos/sound/ct2900-bracket.webp) · [Complete sound gallery](photos/sound/README.md).

Retain this card rather than swapping the stable ESS card from the 386 for now.

## Resources

| Resource | Value |
|---|---|
| Base I/O | 220h |
| Interrupt | 5 |
| Low DMA | 1 |
| High DMA | 5 |
| MPU-401 | 330h |
| BLASTER | A220 I5 D1 H5 P330 T6 |

## Windows driver and observed baseline

SBBASIC was run from DOS (not inside WFW). Installation path C:\SB16, Windows path C:\WINDOWS. The installer wrote CONFIG.SYS, AUTOEXEC.BAT, WIN.INI, SYSTEM.INI and CONTROL.INI and reported backups of originals. It offered replacement of MIDIMAP.CFG; installed version shown in the installer dated 14 Oct 1996. Final [Windows exports](config/windows/README.md) retain Creative native audio drivers; earlier INIs are archived.

After reboot, no errors; Windows startup sound, Control Panel WAV, CANYON.MID, Creative Mixer, and DIAGNOSE 8-bit/16-bit/music all worked. Exact known baseline startup files are [archived](archive/config/creative-baseline/README.md). Keep Creative's native Windows drivers and C:\SB16 installed.

## Final consistent DOS initialization

Replace DIAGNOSE /S and MIXERSET /P /Q in AUTOEXEC with UNISOUND, as on the 386 (different hardware resource values). The restore script:

```bat
SET SOUND=C:\SB16
SET BLASTER=A220 I5 D1 H5 P330 T6
SET MIDI=SYNTH:1 MAP:E
D:\DRIVERS\UNISOUND\UNISOUND.COM /V70 /VW80 /VF80 /VC70 /VL00 /VM00
```

Master 70%, digital/FM 80%, CD 70%, line/mic muted. Included UNISOUND v0.82a is now from the actual P75 source folder and matches the earlier staged binary; owner reports Windows sound and DOS Doom/Jill sound/music working. Do not execute both initialisers on every boot.

## Historical issue: Jill of the Jungle

Digital effects intermittently disappear and return after playing for a few minutes; music remains good. Same observation with UNISOUND and Creative initializer. Doom and Duke3D audio passed earlier; Creative diagnostics and Windows playback passed. This points away from initialization alone but does not prove the game is solely responsible. Owner later reports Jill sound/music working after profile adjustments; longer-play regression worth testing. No root cause established.

Reference: [Phil's Creative drivers](https://www.philscomputerlab.com/creative-labs-drivers.html), [The Retro Web CT2900](https://theretroweb.com/expansioncards/s/creative-sound-blaster-16-value-vibra-ct2900). The owner has supplied the extracted SBBASIC disk (SDR-31STD-1-US Revision 1); see [drivers/SB](drivers/SB/README.md).
