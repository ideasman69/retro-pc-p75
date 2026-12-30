# Ontrack Enhanced 32-Bit Disk Access
Original v1.07 driver extracted directly from the FAT12 root of the owner-supplied Ontrack 9.57 floppy. Patched file independently supplied by owner. Attribution: [OntrackWMod](https://github.com/Tony814/OntrackWMod); expected hashes from the owner's [386 project](https://github.com/ideasman69/retro-pc-386). Not independently built from source.

| Artifact | SHA-1 | Bytes |
|---|---|---:|
| [Original driver](original/ONTRACKW.386) | 643488FBDF2B7620EF9AE476E655F79722D95AD4 | 16412 |
| [Patched driver](patched/ONTRACKW.386) | 0CDF90953E17D6A4F90D11056726252389263357 | 16412 |
| [Original floppy image](../../media/ontrack-9.57.img) | 3CB0505A2441AC4DD69678F80B9C357BE3BED82E | 1474560 |

Computed all SHA-1 values; both drivers match expected values. Floppy matches the earlier 386 archive. Driver binaries differ at 31 byte positions. Hashes establish identity, not hardware safety.

Use the **patched** driver for the P75, not the original. Preserve both separately. Do NOT install a DDO or change MBR/BIOS geometry as part of this Windows optimization. See [storage instructions](../../storage.md#32-bit-windows-disk-and-file-access). Keep 386's separately validated driver and overlay unchanged.
