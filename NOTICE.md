# Third-Party Notices and Maritime / GNSS Specification References

`nmea_ais` (`github:Blood-Libs/nmea-ais`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk/network I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `AeroRust/nmea` (Rust NMEA 0183 Parser)
- **Repository:** <https://github.com/AeroRust/nmea>
- **Commit Studied:** `117d3ba4fa263a692e51ba6fe6e9729599191d37` (`2026-12-17`) and published crates.io release `nmea v0.8.0`
- **Original License:** Apache License, Version 2.0
- **Original Authors / Copyright:**
  - Copyright 2016 Felix Obenhuber `<felix@obenhuber.de>`
  - Copyright 2020 AeroRust `<aerospace.rust@gmail.com>`
  - Contributors: Evgeniy A. Dushistov, Henrik Böving, Lachezar Lechev
- **Role:** Used as a specification, test-vector, and cross-implementation benchmark reference for NMEA 0183 field semantics (`GGA`, `RMC`, `GSA`, `GSV`, `GLL`, `VTG`, `ZDA`, `HDT`, `MWV`, `DPT`, `TXT`), coordinate conversion (`ddmm.mmmm` → decimal degrees `f64`), RMC two-digit year pivot (`1983..=2082`), and XOR checksum validation. No Rust source code was copied; `nmea_ais` is written from scratch in pure Blood with a single-pass SIMD `u8x16` scanner and zero-allocation field parsers.

## Open Standards Implemented

### 1. NMEA 0183 / IEC 61162-1
- **Reference:** National Marine Electronics Association, *NMEA 0183 Standard for Interfacing Marine Electronic Devices* (v2.3 / v3.01 / v4.10 / v4.11) and IEC 61162-1; public documentation via `gpsd` NMEA 0183 Revealed.
- **Scope:** Strict `$`/`!` framing, 8-bit XOR checksum (`*HH`), multi-constellation talkers (`GP`, `GN`, `GL`, `GA`, `GB`, `BD`, `GQ`, `QZ`, `GI`, `HE`, `HC`, `WI`, `SD`, `TI`, `II`, `AI`, `AB`), and 14 typed sentence parsers (`GGA`, `RMC`, `GSA`, `GSV`, `GLL`, `VTG`, `ZDA`, `HDT`, `HDM`, `MWV`, `DBT`, `DPT`, `ROT`, `TXT`).

### 2. ITU-R M.1371-5 (Automatic Identification System — AIS)
- **Reference:** International Telecommunication Union, *Technical characteristics for an automatic identification system using time division multiple access in the VHF maritime mobile frequency band*, **Recommendation ITU-R M.1371-5** (2014), plus IEC 61162-1 VDM/VDO encapsulation and public `gpsd` AIVDM/AIVDO documentation.
- **Scope:** `!AIVDM`/`!AIVDO` framing, 6-bit armored ASCII codec (`48..=87 → 0..=39`, `96..=119 → 40..=63`), MSB-first bit reader/writer (unsigned, two's-complement signed, 6-bit ASCII text), bounded 16-slot multi-fragment `AisReassembler`, and full typed decoders for Message Types `1`, `2`, `3`, `4`, `5`, `18`, `19`, `21` (including Name Extension), and `24` (Part A & Part B, vessel and `98xxxxxxx` auxiliary craft).

## License

This Blood implementation is licensed under the MIT License — see [LICENSE](LICENSE).
