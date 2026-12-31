# NOTICE

`dxf_cad` (`Blood-Libs/dxf-cad`) is an independent, clean-room pure Blood
implementation of the AutoCAD DXF (Drawing Exchange Format — ASCII and Binary)
CAD interchange codec, providing zero-allocation ASCII and Binary code-pair lexers,
a complete 2D/3D CAD drawing model (`HEADER`, `TABLES`, `BLOCKS`, `ENTITIES`),
zero-allocation streaming entity summary scanning, and canonical ASCII and Binary
DXF writers.

## Upstream Reference Studied

- **Project:** `dxf-rs` (crate `dxf` `0.6.2`)
  - **Repository:** <https://github.com/ixmilia/dxf-rs>
  - **Commit SHA (`dxf 0.6.2`):** `9ebb1013110ecc3c1b62f557d4e60bb0bec59d10`
  - **Repository HEAD studied (`0.7.0`):** `ebfbb0a625c605f8120bcb1c54e74aeaf056cbcb`
  - **Crates.io `dxf-0.6.2.crate` SHA-256:** `d33681ca534530e92aeeeb64834b72650a331f5ed4b97148acaadefc30ebb4de`
  - **Original Author / Copyright:** Brett V. Forsgren <brett.forsgren@outlook.com>
  - **Original License:** `MIT`

## Standards & Specifications Implemented

- **AutoCAD DXF Reference (R12 / `AC1009` through R2018 / `AC1032`):**
  - ASCII DXF (LF `\n` and CRLF `\r\n`, trimmed integer group codes, preserved string values).
  - Binary DXF (`"AutoCAD Binary DXF\r\n\x1A\0"` 22-byte sentinel, pre-R13 1-byte/3-byte
    group codes and post-R13 2-byte little-endian group codes, typed little-endian values
    and NUL-terminated strings across official group-code ranges `0..=1071`).
  - Sections `HEADER`, `TABLES` (`LAYER`, `LTYPE`, `STYLE`, `VIEW`), `BLOCKS`, `ENTITIES`
    (`LINE`, `POINT`, `CIRCLE`, `ARC`, `LWPOLYLINE`, `POLYLINE`/`VERTEX`/`SEQEND`,
    `3DFACE`, `SOLID`, `TEXT`, `MTEXT`, `INSERT`, `ELLIPSE`, `SPLINE`, `RAY`, `XLINE`),
    and safe skipping of auxiliary sections (`CLASSES`, `OBJECTS`, `THUMBNAILIMAGE`).

This repository contains no code copied verbatim from the upstream Rust crate; all Blood
source files are original implementations written to match the AutoCAD DXF specification
and `dxf-rs` interoperability, and are licensed under the MIT License (see `LICENSE`).
