# `nmea_ais`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/nmea-ais/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/nmea-ais/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/nmea-ais@v0.1.0 --name nmea_ais`
> **Docs & Benchmarks:** [blood-libs.github.io/nmea-ais/](https://blood-libs.github.io/nmea-ais/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.226 ms | 0.500 ms | **Blood 2.21× faster** |
| WASM32 `Oz` gz | 13.0 KiB | 65.7 KiB | -80% |
| Native ELF / RSS | 182.8 KiB / 1660 KiB | 453.6 KiB / 1968 KiB | -60% ELF |
| LLVM Tests | 22/22 passed (1.34s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) **NMEA 0183** GNSS/maritime parser and **ITU-R M.1371-5 AIS** multi-fragment decoder.

- **100% Pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O.
- **Targets:** Native LLVM (`x86_64`, `aarch64`), Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-Allocation Hot Path:** Single-pass `std.simd.u8x16` XOR checksum + ASCII + framing verifier, direct `[u8]` integer/decimal parsers (`u64` mantissa / single `POW10` division), and `@budget(max_heap_allocs: 0)` proven across all 14 NMEA sentence types, `format_nmea_into`, and single-fragment AIS decoders.

## Installation

Add `nmea_ais` to your `package.blood` dependencies:

```blood
Dep { name: "nmea_ais", caps: [] }
```

## Quick Examples

### Parsing NMEA 0183 Sentences

```blood
let gga: nmea_ais.GgaData = nmea_ais.parse_gga(
    r"$GPGGA,092750.000,5321.6802,N,00630.3372,W,1,8,1.03,61.7,M,55.2,M,,*76"
)?

// Generic dispatch across all 14 supported NMEA sentences (0 heap allocs):
let msg: nmea_ais.NmeaMessage = nmea_ais.parse_nmea_str(
    r"$GPRMC,225446.33,A,4916.45,N,12311.12,W,000.5,054.7,191194,020.3,E,A*2B"
)?

// Format with automatic XOR checksum (*HH):
let framed: str = nmea_ais.format_nmea_sentence("HEHDT,341.8,T")?
// -> "$HEHDT,341.8,T*21"
```

### Stateful Navigation Stream Aggregation

```blood
let state: nmea_ais.NmeaState = nmea_ais.NmeaState.new()
let _ = state.update_bytes(r"$GPGGA,092750.000,5321.6802,N,00630.3372,W,1,8,1.03,61.7,M,55.2,M,,*76")?
let _ = state.update_bytes(r"$HEHDT,341.8,T*21")?
```

### Decoding Single- and Multi-Fragment AIS (`!AIVDM` / `!AIVDO`)

```blood
// Single-fragment Type 1 Class A Position Report:
let pos: nmea_ais.AisClassAPosition = nmea_ais.parse_ais_class_a(
    "!AIVDM,1,1,,B,177KQJ5000G?tO`K>RA1wUbN0TKH,0*5C"
)?

// Multi-fragment Type 5 Static & Voyage Data via AisReassembler:
let reasm: nmea_ais.AisReassembler = nmea_ais.AisReassembler.new()
let _ = reasm.feed_str("!AIVDM,2,1,3,B,55?MbV02;H;s<HtKR20EHE:0@T4@Dn2222222216L961O5Gf0NSQEp6ClRp8,0*1D")?
let res: nmea_ais.AisFeedResult = reasm.feed_str("!AIVDM,2,2,3,B,88888888880,2*24")?
// res is .Complete(.StaticVoyage(v)) with v.vessel_name == "EVER DIADEM", v.destination == "NEW YORK"
```

## Coverage Matrix

### NMEA 0183 Sentences

| Sentence | Description | Zero-Alloc | Parity vs `AeroRust/nmea` |
|---|---|---|---|
| `GGA` | GPS/GNSS Fix Data (UTC, lat/lon, quality, sats, HDOP, alt, geoid, DGPS) | Yes | Full + DGPS age/station ID |
| `RMC` | Recommended Minimum (pre-2.3, 2.3 FAA mode, 4.1 NavStatus, `ddmmyy`) | Yes | Full |
| `GSA` | DOP & Active Satellites (up to 24 PRNs, NMEA 4.1 System ID check) | Yes | Full |
| `GSV` | Satellites in View (integer & decimal fields, NMEA 4.10 hex Signal ID) | Yes | Full + `GN` talker |
| `GLL` | Geographic Position (pre-2.3 & 2.3 FAA mode) | Yes | Full |
| `VTG` | Track Made Good & Ground Speed (true/mag, knots, km/h, FAA mode) | Yes | Full + km/h & FAA mode |
| `ZDA` | UTC Time, Date & Local Time Zone Offset | Yes | Full |
| `HDT` / `HDM` | True & Magnetic Heading | Yes | Full + `HDM` |
| `MWV` | Wind Speed & Angle (`R`/`T`, `K`/`M`/`N`/`S`, `A`/`V`) | Yes | Full |
| `DBT` / `DPT` | Depth Below Transducer & Depth of Water (incl. negative keel offset) | Yes | Full + `DBT` |
| `ROT` | Rate of Turn (`deg/min`, `A`/`V`) | Yes | Added beyond upstream |
| `TXT` | Text Transmission (inline up to 64 bytes) | Yes | Full |
| `NmeaState` | Multi-sentence stream aggregator | — | Equivalent to `nmea::Nmea` |
| `format_nmea_sentence` / `format_nmea_into` | Automatic `*HH` checksum framing | Yes (`_into`) | Added beyond upstream |

### ITU-R M.1371-5 AIS Messages

| Type | Name | Multi-Fragment | Notes |
|---|---|---|---|
| `1`, `2`, `3` | Class A Position Report | Single | MMSI, nav status, ROT raw & deg/min, SOG, accuracy, lon/lat, COG, heading, timestamp, maneuver, RAIM, radio |
| `4` | Base Station Report | Single | MMSI, UTC date/time, accuracy, lon/lat, EPFD, RAIM, radio |
| `5` | Static & Voyage Related Data | 2+ fragments | AIS version, IMO, callsign, vessel name, ship type, dim A/B/C/D, EPFD, ETA, draught, destination, DTE |
| `18` | Standard Class B CS Position Report | Single | MMSI, SOG, accuracy, lon/lat, COG, heading, timestamp, CS/display/DSC/band/msg22/assigned/RAIM flags |
| `19` | Extended Class B CS Position Report | 2 fragments | Position + vessel name, ship type, dim A/B/C/D, EPFD, RAIM, DTE, assigned |
| `21` | Aid-to-Navigation (AtoN) Report | 2 fragments | Aid type, 20-char name + up to 14-char Name Extension, position, dims, EPFD, off-position, virtual aid |
| `24` | Static Data Report (Part A & Part B) | Single | Part A vessel name; Part B ship type, vendor ID, callsign, dims or auxiliary craft (`98xxxxxxx`) mothership MMSI |

## Known Limitations

- Waypoint/radar sentences from `AeroRust/nmea` (`AAM`, `ALM`, `APA`, `BOD`, `BWC`, `BWW`, `GBS`, `GNS`, `GST`, `MDA`, `MTW`, `RMZ`, `TTM`, `VHW`, `WNC`, `ZFO`, `ZTG`) and less common AIS binary/management types (`6`–`17`, `20`, `22`, `23`, `25`–`27`) return `NmeaAisError.UnsupportedSentence` / `NmeaAisError.UnsupportedAisType` and are reserved for future minor releases.
- `GsaData` stores up to `24` inline PRNs per sentence; `TxtData` stores up to `64` inline ASCII bytes.
- `AisReassembler` maintains up to `16` concurrent incomplete multi-fragment sequences with LRU eviction.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `chrono` 0.4 + `nmea` 0.8.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`7249982143315780991`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Workload `105-nmea-ais` — NMEA 0183 Multi-Constellation GNSS Stream Parsing

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.226 ms/call | 0.500 ms/call | **Blood 2.21× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1660 KiB | 1968 KiB | -16% |
| **Native ELF binary** (stripped release) | 182.8 KiB | 453.6 KiB | -60% |
| **Release build time** (cold) | 2.0s | 6.4s | 3.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.391 ms/call | 0.826 ms/call | **Blood 2.11× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 45.4 KiB / **17.4 KiB** | 193.8 KiB / 70.1 KiB | -75% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 31.3 KiB / **13.0 KiB** | 155.3 KiB / 65.7 KiB | -80% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (1.34s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.21× faster natively** (`0.226 ms` vs `0.500 ms`) and **Blood is 2.11× faster in WASM32** (-80% `Oz` gz), with `0 unsafe`, `caps: []`, -60% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the MIT License ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream `AeroRust/nmea` and ITU-R M.1371-5 / NMEA 0183 credits.
