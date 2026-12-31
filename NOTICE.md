# NOTICE

`ublox_ubx` (`Blood-Libs/ublox-ubx`) is an independent, clean-room pure Blood
implementation of the **u-blox UBX binary GNSS/GPS protocol** (u-blox 8 / M8 / M9 /
ZED-F9P / M10, protocol versions 18–33+), featuring RFC 1145 / u-blox §32.4 Fletcher-8
framing and checksums, strict and stream-resync framing iterators (skipping interleaved
NMEA/RTCM/noise), `@derive(Copy)` zero-allocation typed views for 25 core UBX packet
types across `NAV`, `RXM`, `ACK`, `CFG`, `MON`, and `TIM`, single-pass zero-alloc stream
summarization, and both zero-allocation (`SliceUbxWriter`) and growable (`UbxWriter`)
canonical frame encoders.

## Upstream Reference Studied

- **Project:** `ublox-rs/ublox` (crate `ublox` `0.10.0`, proc-macro `ublox_derive` `0.6.0`)
  - **Repository:** <https://github.com/ublox-rs/ublox>
  - **Published Crate Commit SHA (`0.10.0`, `.cargo_vcs_info.json`):** `284e7fb16025a16d93ea7dec16cf8d3b5aeadc02` (`path_in_vcs: "ublox"`)
  - **Repository HEAD Studied:** `2f03f0f7b1d8d2bc530d0adfc9477c339e006766`
  - **Original Authors & Copyright:** Copyright (c) 2020 Lane Kolbly (`lane@rscheme.org`) and `ublox-rs` contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **u-blox 8 / M8, u-blox 9 / ZED-F9P, and u-blox M10 Receiver Description Including Protocol Specification (UBX Interface Description):**
  - Binary UBX framing (`0xB5 0x62` sync, `class: u8`, `id: u8`, `length: u16 LE`, payload, 8-bit Fletcher checksum `CK_A`/`CK_B` per RFC 1145 / u-blox §32.4).
  - **NAV (`0x01`):** `NAV-POSECEF` (`0x01`, 20B), `NAV-POSLLH` (`0x02`, 28B), `NAV-STATUS` (`0x03`, 16B), `NAV-DOP` (`0x04`, 18B), `NAV-SOL` (`0x06`, 52B), `NAV-PVT` (`0x07`, 92B), `NAV-VELECEF` (`0x11`, 20B), `NAV-VELNED` (`0x12`, 36B), `NAV-HPPOSECEF` (`0x13`, 28B), `NAV-HPPOSLLH` (`0x14`, 36B), `NAV-TIMEGPS` (`0x20`, 16B), `NAV-TIMEUTC` (`0x21`, 20B), `NAV-CLOCK` (`0x22`, 20B), `NAV-SAT` (`0x35`, 8B + N×12B), `NAV-RELPOSNED` (`0x3C`, 40B v0 & 64B v1).
  - **RXM (`0x02`):** `RXM-RAWX` (`0x15`, 16B + N×32B with IEEE-754 f64/f32 observations), `RXM-RTCM` (`0x32`, 8B).
  - **ACK (`0x05`):** `ACK-NAK` (`0x00`, 2B), `ACK-ACK` (`0x01`, 2B).
  - **CFG (`0x06`):** `CFG-MSG` (`0x01`, 2B/3B/8B), `CFG-RATE` (`0x08`, 6B).
  - **MON (`0x0A`):** `MON-VER` (`0x04`, 40B + N×30B NUL-terminated UTF-8 extensions), `MON-HW` (`0x09`, 60B).
  - **TIM (`0x0D`):** `TIM-TP` (`0x01`, 16B), `TIM-TM2` (`0x03`, 28B).

This repository contains no code copied verbatim from any upstream crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under
the MIT License (see `LICENSE`).
