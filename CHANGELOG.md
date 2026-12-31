# Changelog

All notable changes to `nmea_ais` are documented in this file.

## [0.1.0] — 2026-12-31

### Added
- **Zero-copy SIMD NMEA/AIS Frame Scanner (`scanner.blood`):**
  - Single-pass `std.simd.u8x16` XOR checksum + strict ASCII + embedded-delimiter validation.
  - Zero-allocation direct `[u8]` integer, decimal (`u64` mantissa / single `POW10` division), `ddmm.mmmm` coordinate, `hhmmss.sss` UTC time, and `ddmmyy` date parsers.
  - `format_nmea_into` (zero-alloc) and `format_nmea_sentence` with automatic `*HH` XOR checksums.
- **NMEA 0183 Parser (`nmea.blood`, `types.blood`):**
  - Full zero-allocation typed parsers for `GGA`, `RMC`, `GSA`, `GSV`, `GLL`, `VTG`, `ZDA`, `HDT`, `HDM`, `MWV`, `DBT`, `DPT`, `ROT`, and `TXT`.
  - Stateful `NmeaState` navigation stream aggregator (`update_message`, `update_bytes`, `update_stream`).
- **ITU-R M.1371-5 AIS Decoder & Encoder (`ais.blood`):**
  - `!AIVDM`/`!AIVDO` framing parser, 6-bit armored ASCII codec (`decode_ais_armored_into`, `encode_ais_armored`, `format_aivdm`, `format_aivdm_fragments`).
  - Zero-allocation `BitReader` and `BitWriter` (unsigned, signed two's complement, 6-bit ASCII with `@`/space trimming).
  - Bounded 16-slot multi-fragment `AisReassembler` keyed by `(own_vessel, seq_id, channel)`.
  - Typed decoders for AIS Message Types `1`, `2`, `3`, `4`, `5`, `18`, `19`, `21` (with Name Extension), and `24` (Part A & Part B, including auxiliary craft mothership MMSI).
- **Verification & Quality Gates:**
  - `nmea_tests.blood`, `ais_tests.blood`, and `property_budget_tests.blood` (`@budget(max_heap_allocs: 0)` proofs and `std.Tape` property/fuzz tests).
  - `caps: []`, `0 unsafe`, `0 extern service`, `0 lint findings`, 100% pass on Blood `v0.0.26` VM.
