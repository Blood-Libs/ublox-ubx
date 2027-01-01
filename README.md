# `ublox_ubx` — Pure Blood Zero-Alloc u-blox UBX GNSS/GPS Protocol Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ublox-ubx/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ublox-ubx/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ublox-ubx@v0.1.0 --name ublox_ubx`
> **Docs & Benchmarks:** [blood-libs.github.io/ublox-ubx/](https://blood-libs.github.io/ublox-ubx/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.124 ms | 0.159 ms | **Blood 1.28× faster** |
| WASM32 `Oz` gz | 5.9 KiB | 16.7 KiB | -65% |
| Native ELF / RSS | 147.8 KiB / 1856 KiB | 327.2 KiB / 2240 KiB | -55% ELF |
| LLVM Tests | 54/54 passed (1.33s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary parser, stream-resync scanner, and canonical frame
encoder for the **u-blox UBX GNSS/GPS protocol** (u-blox 8 / M8 / M9 / ZED-F9P / M10,
protocol versions 18–33+) in pure **Blood `v0.0.26`**, providing zero-copy typed parity
with `ublox-rs/ublox` (`0.10.0`, MIT) with **0 heap allocations** on every read and
slice-write path.

## Supported Protocol Features

- **Framing & Fletcher-8 Checksum (`frame.blood`):**
  - Sync markers `0xB5 0x62`, 16-bit LE payload length, and RFC 1145 / u-blox §32.4
    8-bit Fletcher checksum (`fletcher8`, `fletcher8_parts`, incremental `Fletcher8Hasher`).
  - `@derive(Copy)` `UbxFrameView` (`parse`, `parse_exact`, `parse_unverified`,
    `verify_checksum`) and `UbxFrameIter` supporting both **strict** contiguous parsing
    and **stream-resync** mode (using SIMD-backed byte search to skip interleaved NMEA
    sentences, RTCM frames, false sync markers, and corrupted checksums).
- **Zero-Alloc Typed NAV Views (`packets_nav.blood`, `@derive(Copy)`):**
  - `NavPosEcefView` (`0x01 0x01`, 20B), `NavPosLlhView` (`0x01 0x02`, 28B),
    `NavStatusView` (`0x01 0x03`, 16B), `NavDopView` (`0x01 0x04`, 18B),
    `NavSolView` (`0x01 0x06`, 52B), `NavPvtView` (`0x01 0x07`, 92B — full UTC date/time,
    RTK carrier-phase fix flags, position/velocity/heading/magnetic declination),
    `NavVelEcefView` (`0x01 0x11`, 20B), `NavVelNedView` (`0x01 0x12`, 36B),
    `NavHpPosEcefView` (`0x01 0x13`, 28B), `NavHpPosLlhView` (`0x01 0x14`, 36B),
    `NavTimeGpsView` (`0x01 0x20`, 16B), `NavTimeUtcView` (`0x01 0x21`, 20B),
    `NavClockView` (`0x01 0x22`, 20B), `NavSatView` (`0x01 0x35`, 8B + N×12B with
    zero-alloc `NavSatItemIter` and full SV signal/health/correction flag decoding),
    `NavRelPosNedView` (`0x01 0x3C`, both 40B v0 proto23 and 64B v1 proto27+ layouts).
- **Zero-Alloc Typed RXM, ACK, CFG, MON & TIM Views (`packets_other.blood`, `@derive(Copy)`):**
  - **RXM (`0x02`):** `RxmRawxView` (`0x15`, 16B + N×32B raw pseudorange/carrier-phase/Doppler
    IEEE-754 measurements via zero-alloc `RxmRawxMeasIter`), `RxmRtcmView` (`0x32`, 8B).
  - **ACK (`0x05`):** `AckAckView` (`0x01`, 2B), `AckNakView` (`0x00`, 2B).
  - **CFG (`0x06`):** `CfgRateView` (`0x08`, 6B), `CfgMsgView` (`0x01`, 2B poll / 3B single / 8B all-ports).
  - **MON (`0x0A`):** `MonVerView` (`0x04`, 40B + N×30B NUL-terminated UTF-8 extensions via
    zero-alloc `MonVerExtIter`), `MonHwView` (`0x09`, 60B).
  - **TIM (`0x0D`):** `TimTpView` (`0x01`, 16B), `TimTm2View` (`0x03`, 28B).
  - Unified `@derive(Copy)` `UbxPacketView` dispatcher (`decode` / `decode_known`) and
    single-pass zero-alloc stream scanners `scan_ubx_summary` / `scan_ubx_summary_strict`.
- **Canonical Zero-Alloc & Growable Writers (`writer.blood`):**
  - Zero-alloc `SliceUbxWriter` (`mut [u8]`) and growable `UbxWriter` (`std.bytes.Bytes`)
    encoding raw frames, poll requests, and all 25 typed packet formats with automatic
    `0xB5 0x62` sync, little-endian lengths, and Fletcher-8 checksums.

## Parity Coverage vs Upstream (`ublox-rs/ublox` `0.10.0`)

| Capability | `ublox 0.10.0` (Rust) | `ublox_ubx 0.1.0` (Blood) |
|---|---|---|
| UBX framing + Fletcher-8 checksum | Yes (`Parser` + `DualBuffer`) | **Zero-alloc `UbxFrameView` + `Fletcher8Hasher` + `fletcher8`** |
| Mixed-stream NMEA/noise resync | `consume_ubx` / `consume_ubx_rtcm_nmea` | **SIMD-accelerated `UbxFrameIter.resync` + `Strict` mode** |
| Core NAV (15 msgs incl. `NavPvt`, `NavSat`, `NavRelPosNed` v0/v1, `NavHpPos*`) | Protocol feature-gated (`ubx_proto14..33`) | **Unified zero-alloc views supporting both v0 & v1 layouts** |
| RXM (`RxmRawx` + `RxmRtcm`), ACK, CFG (`Rate`/`Msg`), MON (`Ver`/`Hw`), TIM (`Tp`/`Tm2`) | Yes | **Full zero-alloc views + repeated-block iterators** |
| Canonical typed frame encoding (all 25 packets + raw + poll) | Send-only subset (`Cfg*`, `NavResetOdo`, `UbxPacketRequest`) | **Full zero-alloc `SliceUbxWriter` + growable `UbxWriter`** |
| Single-pass stream telemetry summary | Manual loop | **Built-in zero-alloc `scan_ubx_summary`** |
| Specialized MGA / ESF / SEC / CFG-VALKEY packets | Separate packet modules | Accessible cleanly via `UbxFrameView` / `UbxPacketView.Unknown` |
| Purity & Freestanding WASM32 | `#![no_std]` with `bitflags`, `chrono`, `num-traits`, `ublox_derive` | **`caps: []`, `0 unsafe`, `0` external deps, `0` host imports** |

## Installation

Add `ublox_ubx` to your `package.blood`:

```blood
Package {
    name: "my_gnss_app"
    src: "."
    deps: [
        Dep { name: "ublox_ubx", git: "https://github.com/Blood-Libs/ublox-ubx", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Stream Resync & Typed Packet Inspection (`0` Heap Allocations)

```blood
let it: ublox_ubx.UbxFrameIter = ublox_ubx.UbxFrameIter.resync(serial_bytes)
loop {
    let .Some(frame) = it.next()? else { break }
    match frame.decode()? {
        .NavPvt(pvt) => {
            let lat_deg: f64 = pvt.lat_deg()
            let lon_deg: f64 = pvt.lon_deg()
            let rtk: ublox_ubx.CarrierSolutionStatus = pvt.carr_soln()
        }
        .NavSat(sat) => {
            let sit: ublox_ubx.NavSatItemIter = sat.svs()
            loop {
                let .Some(sv) = sit.next() else { break }
                if sv.sv_used() {
                    let cno_dbhz: u8 = sv.cno()
                }
            }
        }
        .RxmRawx(rawx) => {
            let mit: ublox_ubx.RxmRawxMeasIter = rawx.measurements()
            loop {
                let .Some(m) = mit.next() else { break }
                let pr_m: f64 = m.pr_mes()
            }
        }
        _ => {}
    }
}
```

### Zero-Alloc Slice Writer (`SliceUbxWriter`)

```blood
let buf: [u8; 128] = [0u8; 128]
let w: ublox_ubx.SliceUbxWriter = ublox_ubx.SliceUbxWriter.new()
w.write_cfg_rate(mut buf, ublox_ubx.CfgRateSpec {
    meas_rate_ms: 100u16,
    nav_rate: 1u16,
    time_ref: ublox_ubx.TimeReference.to_u16(.Gps),
})?
w.write_cfg_msg_single(mut buf, ublox_ubx.CLASS_NAV, ublox_ubx.MSG_NAV_PVT, 1u8)?
let wire: [u8] = buf[0u64..w.written_len()]
```

## Verification & Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `54/54` passing (`failed=0, refused=0`), including
  `@budget(max_heap_allocs: 0)` proofs across `fletcher8`, `UbxFrameIter` (strict &
  resync), all 25 typed packet views (`NavPvt`, `NavSat` + `NavSatItemIter`, `RxmRawx` +
  `RxmRawxMeasIter`, `MonVer` + `MonVerExtIter`), `scan_ubx_summary`, and
  `SliceUbxWriter`, plus `std.Tape` property tests and zero-trap fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ublox` 0.10.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2049205313788377734`), ABBA interleaving, and `5×` liveness gates. Full harness and all 260 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 258-ublox-ubx Benchmark Workload (u-blox UBX GNSS/GPS Binary Protocol)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.124 ms/call | 0.159 ms/call | **Blood 1.28× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1856 KiB | 2240 KiB | -17% |
| **Native ELF binary** (stripped release) | 147.8 KiB | 327.2 KiB | -55% |
| **Release build time** (cold) | 2.3s | 12.7s | 5.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.146 ms/call | 0.210 ms/call | **Blood 1.43× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 13.4 KiB / **5.3 KiB** | 49.1 KiB / 17.6 KiB | -70% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.3 KiB / **5.9 KiB** | 43.1 KiB / 16.7 KiB | -65% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=54 executed=54 passed=54 failed=0 skipped=0 refused=0` (1.33s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.28× faster natively** (`0.124 ms` vs `0.159 ms`) and **Blood is 1.43× faster in WASM32** (-65% `Oz` gz), with `0 unsafe`, `caps: []`, -55% native ELF, and -17% Peak RSS.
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

Inspired by [`ublox-rs/ublox`](https://github.com/ublox-rs/ublox) (`ublox 0.10.0`, MIT)
and the u-blox UBX Receiver Interface Descriptions. Independent pure Blood implementation
licensed under the MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
