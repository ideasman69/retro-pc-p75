# Graphics — Diamond Stealth 64 DRAM T

## Identification

| Field | Installed card |
|---|---|
| Manufacturer / model | Diamond Stealth 64 DRAM T PCI |
| PCB revision | B1 |
| Graphics chip | S3 Trio64 86C764X, B0C2AA 9543 KC145 |
| Memory | 2 MB DRAM; four Hyundai HY514260BJC-60 chips |
| PCI vendor:device | 5333:8811 |
| POST resource | IRQ 10; bus 0, device 17, function 0 |

![Diamond Stealth 64 component side](photos/graphics/diamond-stealth64-component-side.webp)

![Diamond Stealth 64 solder side](photos/graphics/diamond-stealth64-solder-side.webp)

[VGA bracket](photos/graphics/diamond-stealth64-bracket.webp) · [Complete gallery and photo provenance](photos/graphics/README.md).

## Windows

Driver family S3 Trio64/32 1.70.04, chosen mode **800×600, 64K colours (16-bit), SF (small fonts)**. Owner confirmed this works and is a good balance. An earlier selected mode caused the BenQ FP91G+ to report Out of Range; the exact rejected mode was not captured here. If that recurs, exit/reboot to DOS, run Windows SETUP from C:\WINDOWS and select a known-good VGA mode before reapplying the driver.

The 2 MB card can physically hold a 960,000-byte 800×600×16-bit framebuffer; supported refresh rates and high-colour modes depend on the actual driver and monitor. No need to maximise resolution if it harms usability or performance.

The owner has supplied the exact P75 S3 source package (version 1.70.04, dated 22 September 1997). See [drivers/S3](drivers/S3/README.md).
