# Changelog

All notable changes to `ublox_ubx` (`Blood-Libs/ublox-ubx`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Wire Constants & GNSS Domain Enums (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `UbxError` (`Truncated`, `BadSync`, `BadChecksum`,
    `InvalidPayloadLength`, `InvalidField`, `UnknownPacket`, `BufferTooSmall`,
    `PayloadTooLarge`), all `CLASS_*`, `MSG_*`, and `LEN_*` wire constants, and domain
    enums (`GnssId`, `GnssFixType`, `CarrierSolutionStatus`, `TimeReference`,
    `AntennaStatus`, `AntennaPower`, `JammingState`, `NavSatQualityIndicator`,
    `NavSatHealth`, `NavSatOrbitSource`).
- **Fletcher-8 Checksum & Zero-Alloc Framing (`frame.blood`):**
  - Batch `fletcher8` / `fletcher8_parts` and incremental `Fletcher8Hasher` (RFC 1145 /
    u-blox §32.4).
  - `@derive(Copy)` `UbxFrameView` (`parse`, `parse_exact`, `parse_unverified`,
    `verify_checksum`) and `UbxFrameIter` supporting both `Strict` mode and SIMD-backed
    `Resync` mode (skipping interleaved NMEA sentences, RTCM frames, stray sync bytes,
    and checksum-corrupted frames with `skipped_bytes()` / `checksum_errors()` metrics).
- **Zero-Alloc Typed NAV Packet Views (`packets_nav.blood`):**
  - `@derive(Copy)` views for all 15 essential UBX-NAV packets: `NavPosEcefView`,
    `NavPosLlhView`, `NavStatusView`, `NavDopView`, `NavSolView`, `NavPvtView`,
    `NavVelEcefView`, `NavVelNedView`, `NavHpPosEcefView`, `NavHpPosLlhView`,
    `NavTimeGpsView`, `NavTimeUtcView`, `NavClockView`, `NavSatView` (`+ NavSatItemView`
    & zero-alloc `NavSatItemIter`), and `NavRelPosNedView` (supporting both 40B v0
    proto23 and 64B v1 proto27+ RTK baseline layouts).
- **Zero-Alloc Typed RXM, ACK, CFG, MON & TIM Views + Scanner (`packets_other.blood`):**
  - `@derive(Copy)` views for `RxmRawxView` (`+ RxmRawxMeasView` & `RxmRawxMeasIter`
    exposing both exact IEEE-754 bit getters and `f64`/`f32` values), `RxmRtcmView`,
    `AckAckView`, `AckNakView`, `CfgRateView`, `CfgMsgView` (2B poll / 3B single-port /
    8B all-ports), `MonVerView` (`+ MonVerExtIter` with NUL + UTF-8 validation),
    `MonHwView`, `TimTpView`, and `TimTm2View`.
  - Unified `@derive(Copy)` `UbxPacketView` dispatcher (`decode` & `decode_known`) and
    single-pass zero-alloc stream scanners `scan_ubx_summary` & `scan_ubx_summary_strict`.
- **Canonical Zero-Alloc & Growable Frame Writers (`writer.blood`):**
  - Zero-alloc `SliceUbxWriter` (`mut [u8]`) and growable `UbxWriter` (`std.bytes.Bytes`)
    emitting raw frames, poll requests, and all 25 typed packet formats with automatic
    `0xB5 0x62` sync, little-endian payload lengths, and Fletcher-8 checksums.
- **Verification Suite (`frame_tests.blood`, `packets_writer_tests.blood`, `budget_property_tests.blood`):**
  - 54 BIR VM tests covering Fletcher-8 vectors, mixed NMEA/UBX resync recovery,
    upstream `ublox 0.10.0` `MON-VER` ROM/Flash byte vectors, all 25 typed packets,
    writer parity, `@budget(max_heap_allocs: 0)` proofs across decode & `SliceUbxWriter`,
    `std.Tape` property tests, and zero-trap fuzzing.
