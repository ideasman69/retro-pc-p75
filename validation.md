# Validation log

## 28–29 December 2026 — observed findings

| Test | Result |
|---|---|
| Boot / POST | Pass; P75 identified, 16 MB memory |
| BIOS turbo button vs direct jumper | No speed change in Landmark; LED output changes |
| Boot Up System Speed High vs Low | No benchmark difference |
| A/B drive selection | Pass; 3.5 A, 5.25 B |
| Floppy media read/write | Not explicitly recorded on both |
| CD data read | Pass |
| Windows startup | Pass |
| S3 800×600 / 64K SF | Pass; earlier mode out of range |
| Native WFW SMB | Pass, games copied |
| Windows WAV/MIDI/startup sound | Pass with Creative DOS init |
| Creative Mixer | Pass |
| Creative DIAGNOSE 8-bit, 16-bit and music | Pass |
| Doom, Duke3D audio | Pass (earlier hardware test) |
| Jill music and digital effects | Initially intermittent; later owner confirms Jill sound/music working |
| Memtest overnight | 7 completed passes, zero errors |
| Disk image | Later acquired on 30 December; see below |

## Conventional memory before new boot menu

Source: [MEM screenshot 1](photos/diagnostics/creative-baseline-mem-list.jpeg), [MEM screenshot 2](photos/diagnostics/creative-baseline-mem-summary.jpeg); Creative initializer baseline after reinstall. Exact startup files preserved in archive.

| Measurement | Bytes | Display |
|---|---:|---:|
| Conventional total | 654336 | 639 KB approx. |
| Conventional used | 66880 | 65 KB approx. |
| Conventional free | 587456 | 574K |
| Largest executable | 587184 | 573K |
| Upper memory total/free | 0 | 0K |
| XMS total | 15728640 | 15 MB |
| XMS free | 13565952 | 12.94 MiB |

Conventional allocations include SMARTDRV 29,024 B, SHSUCDX 6,240 B, VIDE-CDD 5,024 B, IFSHLP 3,872 B, COMMAND 2,928 B, HIMEM 1,168 B, SETVER 480 B, MSDOS 18,029 B. DOS resident in HMA. Rounded columns need not sum exactly.

## Optimized MEM /C /P (owner screenshots)
Captured after /C and LH RTSPKT; before final SMARTDRV size/order retest.

| Profile | Free conventional bytes | Largest executable bytes | Free UMB bytes | Largest UMB bytes | XMS free bytes |
|---|---:|---:|---:|---:|---:|
| WFW | 628896 | 628800 | 115440 | 115296 | 14282752 |
| DOSNET | 628848 | 628752 | 93152 | 92608 | 14282752 |
| GAMING | 628880 | 628784 | 119312 | 119008 | 14282752 |

All three display 614K conventional free and largest executable. Before /C, WFW had 622720 free (SHSUCDX 6176 low). Earlier DOSNET 596512 free; SHSUCDX 6176 and RTSPKT 26160 low. Optimized SHSUCDX 6240 high, RTSPKT 26160 high. IFSHLP WFW only. DOS HMA and EMM386 UMB all profiles. SMARTDRV final 2048/128 KiB, read yes/write no, confirmed separately.

## RAM diagnostic
Memtest86+ v4.10: Pentium 74.5 MHz, Intel i430VX, 16 MB, cache on, ECC off, standard tests. Seven passes, zero errors, after 1:49:02; eighth pass 41% underway. L2 unknown to Memtest (not proof absent); final POST separately reports 256K Pipelined Burst L2. This supports RAM stability, not all hardware.

![Memtest86+ seven passes, zero errors](photos/diagnostics/memtest-seven-passes.webp)

See [diagnostic gallery and provenance](photos/diagnostics/README.md) for all memory, cache and disk checks.

## Final fresh build — 30 December 2026

| Test | Result |
|---|---|
| Fresh reinstall | Owner completed and supplied boot, Windows and mTCP exports |
| Windows networking and sound | Pass, file and printer sharing switched off |
| DOS networking, DHCP and FTP | Pass |
| DOS games with sound | Pass; Doom and Jill specifically confirmed earlier |
| Patched Ontrack disk access | Active, 32-bit |
| C: and D: file access | Both 32-bit |
| Permanent swapfile / file cache | 51408 KB active on C: / 4096 KB |
| C: ScanDisk | Directory, FAT, file system and surface scan: no problems |
| D: ScanDisk | Directory, FAT, file system and surface scan: no problems |
| Full image | Acquired, computed MD5 and SHA-1 supplied; verification not separately confirmed |

Evidence: [final storage UI](photos/windows/fresh-build-storage.jpeg), [C: first](photos/diagnostics/scandisk-c-1.webp) and [second](photos/diagnostics/scandisk-c-2.webp), [D: first](photos/diagnostics/scandisk-d-1.webp) and [second](photos/diagnostics/scandisk-d-2.webp); [image filename and hashes](archive/image-record.md). Historical [WinBench runs](benchmarks.md) used smaller permanent swapfile; largest uplift was from file access and 4 MiB cache.

## Final acceptance checklist
- [x] Fresh rebuild and configuration exports obtained, WIN.INI from first export.
- [x] All three optimized MEM profiles previously displayed 614K conventional; SMARTDRV final 2048/128 read-only screenshot.
- [x] Windows sound/network; DOS games and mTCP networking/FTP; no CuteMouse by choice.
- [x] Seven Memtest passes, zero errors.
- [x] Final BIOS setup and POST photographed 31 December 2026; [settings and detected resources](motherboard.md).
- [x] 32-bit disk and file access active and 4096 KB file cache restored; permanent ~50 MiB swapfile.
- [x] Full ScanDisk on C: and D: clean.
- [x] Whole-disk image acquired; computed hashes recorded.
- [ ] Confirm independent image verification (matching verification hashes/FTK result); optional test restore to spare disk.
- [ ] Cross-volume Windows copy/readback against independently known originals after reboot; not reported. ScanDisk checks filesystem integrity, not every file's original contents.
- [ ] Confirm Beyond Compare binary round-trip and FTPSRV overwrite on disposable test files; overwrite option added to repo, not separately retested on PC.
- [ ] Optional: repeat MEM /C /P against exact final startup, CD/floppy A/B read/write and CD audio, exact translated disk geometry/remaining capacity, independent L2 performance, CMOS retention and warm-reboot/long play tests.

No reported blocking failure for normal use. Outstanding tests are not recorded as passes. Image remains external. Earlier memory/benchmark photos retained in [evidence index](photos/README.md).
