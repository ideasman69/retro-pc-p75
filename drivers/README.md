# Driver inventory — owner-supplied P75 restore sources

The owner provided the P75 driver and mTCP source tree in p75.zip on 29 December 2026. Its packages are preserved byte-for-byte, with this repository's explanatory README files updated separately. Driver directory names match the supplied DOS source tree (S3 and SB).

| Package | Contents | Provenance / state |
|---|---|---|
| [CDROM](CDROM/README.md) | VIDE-CDD.SYS v2.14, SHSUCDX.COM v3.10 and manual | Current P75 source; older v3.09 observed earlier retained in archive |
| [UNISOUND](UNISOUND/README.md) | v0.82a binary and manual | Actual P75 source; binary matches previous staged version |
| [RTL8139](RTL8139/README.md) | WFW311 driver and diagnostic | Actual P75 source; binaries match previous staged copies |
| [S3](S3/README.md) | S3 Trio 1.70.04 driver package | Exact supplied installer files, 1997-09-22 |
| [SB](SB/README.md) | Creative SBBASIC disk, SDR-31STD-1-US Rev 1 | Exact supplied extracted DOS/WFW installer |
| [mTCP](../MTCP/README.md) | DOS TCP/IP, RTSPKT, configuration, FTP helper | Final owner-supplied P75 tree; DHCP and FTPSRV confirmed; MTCP.CFG adds overwrite option |
| [ONTRACK](ONTRACK/README.md) | Original and patched Windows driver, SHA-1 verified | Patched FastDisk tested on P75 |

No ESS driver binaries, UMC packet driver, WD VGA, installed disk overlay, OS media, or unrelated hardware candidates transferred from the 386. Verify distribution rights before public redistribution.
