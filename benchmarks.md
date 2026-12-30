# WinBench 3.1 — P75 storage
Apparent Disk WINMARK; caching and possible lazy writes included, not raw media speed. WinBench identifies CPU as 72 MHz 80486+80x87; actual Pentium 75. Single runs, not statistical samples.

| Test | Swapfile | Disk access | C:/D: file | VCACHE KB | Score | vs revised baseline |
|---|---|---|---|---:|---:|---:|
| Original | Temporary 53248 KB | MS-DOS | 16/16 | Off | 78915 | -1.88% |
| Revised | Permanent 20475 KB | BIOS | 16/16 | Off | 80424 | 0% |
| 2 | Permanent 20475 KB | 32-bit Ontrack | 16/16 | Off | 81185 | +0.95% |
| 3 | Permanent 20475 KB | 32-bit Ontrack | 32/32 | 4096 | 181553 | +125.74% |
| 4 | Permanent 20475 KB | 32-bit Ontrack | 32/32 (unchanged) | 2048 | 127901 | +59.04% |

## 4096-byte transfers (bytes/sec)

| Test | Seq read | Seq write | Random read | Random write |
|---|---:|---:|---:|---:|
| Original | 3831749 | 3277454 | 384356 | 475065 |
| Revised | 3727507 | 3455642 | 392745 | 478460 |
| 2 | 3562024 | 3724418 | 396116 | 461936 |
| 3 | 4298140 | 5053063 | 854561 | 2187913 |
| 4 | 4241759 | 4937420 | 553088 | 1053234 |

4 MiB vs 2 MiB: +41.9% score, +54.5% random read and +107.7% random write at 4096 B. Sequential throughput nearly identical. Disk-only benefit small; largest uplift after enabling file access/cache. These results do not demonstrate data integrity. 4 MiB selected for restore; keep 386 separate (8 MiB RAM). [Complete transcribed CSV](benchmarks.csv): benchmark 2 random-write 512 B obscured by cursor and intentionally blank.

Final fresh rebuild retained 4096 KB file cache and moved from the benchmark’s 20 MiB permanent swapfile to ~50 MiB (51408 KB active). The new swapfile configuration was not separately benchmarked.

Evidence: [benchmark and Disk Status photographs](photos/README.md).
