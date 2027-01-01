# `dxf_cad` — Pure Blood Zero-Alloc AutoCAD DXF (ASCII & Binary) Parser, CAD Model & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/dxf-cad/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/dxf-cad/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/dxf-cad@v0.1.0 --name dxf_cad`
> **Docs & Benchmarks:** [blood-libs.github.io/dxf-cad/](https://blood-libs.github.io/dxf-cad/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.508 ms | 1.734 ms | **Blood 3.41× faster** |
| WASM32 `Oz` gz | 42.0 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 292.4 KiB / 2372 KiB | 1059.1 KiB / 5404 KiB | -72% ELF |
| LLVM Tests | 36/36 passed (1.06s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Complete, clean-room, high-speed **AutoCAD DXF (Drawing Exchange Format — ASCII & Binary)**
lexer, 2D/3D CAD drawing model, zero-allocation streaming scanner, parser, and canonical writer
in pure **Blood `v0.0.26`**, inspired by [`ixmilia/dxf-rs`](https://github.com/ixmilia/dxf-rs) (`dxf 0.6.2`, MIT).

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero I/O — works identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation ASCII & Binary code-pair lexers:**
  - `AsciiPairIter` (`@derive(Copy)`) + `CodePairView` (`@derive(Copy)`) scan LF (`\n`), CRLF (`\r\n`),
    optional UTF-8 BOM, whitespace-padded integer group codes (`0..=1071`), and space-preserving
    string values with **0 heap allocations** and fast exact single-rounding IEEE-754 `f64`
    decimal parsing (`parse_ascii_f64`) + `std.num.parse_f64_bytes` scientific fallback.
  - `BinaryPairIter` (`@derive(Copy)`) + `BinaryPairView` (`@derive(Copy)`) strictly validate
    the 22-byte `"AutoCAD Binary DXF\r\n\x1A\0"` sentinel and automatically detect pre-R13
    (`AC1009`, 1-byte / `255`+`i16` group codes, 2-byte booleans) vs post-R13 (`AC1012`–`AC1032`,
    2-byte LE group codes, 1-byte booleans), decoding NUL-terminated strings, binary chunks,
    `i16`/`i32`/`i64`, and IEEE-754 `f64` little-endian payloads with **0 heap allocations**.
  - Proved under `@budget(max_heap_allocs: 0)` for `AsciiPairIter`, `BinaryPairIter` (R12 & R2000+),
    `EntityStreamCursor`, and `scan_entities_summary`.
- **Complete 2D/3D CAD drawing model:**
  - `HEADER` (`$ACADVER` `AC1009`..`AC1032`, `$INSBASE`, `$EXTMIN`, `$EXTMAX`, `$LIMMIN`, `$LIMMAX`, `$MEASUREMENT`, `$INSUNITS`, `$CLAYER`).
  - `TABLES` (`LAYER` with positive/negative ACI color -> `is_on`, `LTYPE` with dash patterns, `STYLE`, `VIEW`), safely skipping auxiliary tables (`APPID`, `VPORT`, `UCS`, `DIMSTYLE`, `BLOCK_RECORD`).
  - `BLOCKS` (`BLOCK`..`ENDBLK` with embedded entities).
  - `ENTITIES` — all 15 core CAD entities: `LINE` (`3DLINE`), `POINT`, `CIRCLE`, `ARC`,
    `LWPOLYLINE` (multi-vertex with `start_width`, `end_width`, `bulge`), `POLYLINE`/`VERTEX`/`SEQEND`,
    `3DFACE`, `SOLID`, `TEXT`, `MTEXT` (multi-chunk `3` + `1`), `INSERT` (with `ATTRIB`..`SEQEND` skip),
    `ELLIPSE`, `SPLINE` (knots, weights, control points, fit points, tangents), `RAY`, and `XLINE`.
  - Safe skipping of `CLASSES`, `OBJECTS`, `THUMBNAILIMAGE`, and unsupported entity types, plus
    3D `Drawing.compute_bounds()` and legacy Windows-1252 string decoding (`std.text.from_windows_1252`).
- **Canonical ASCII & Binary writers:** `write_dxf_ascii`, `write_dxf_binary`, and reusable `DxfWriter`
  with exact `write -> parse -> eq` round-trip fidelity across ASCII, Binary R12 (`AC1009`), and
  Binary R2000+ (`AC1015`..`AC1032`).

## Installation

Add `dxf_cad` to your `package.blood`:

```blood
Package {
    name: "my_cad_tool"
    src: "."
    deps: [
        Dep { name: "dxf_cad", git: "https://github.com/Blood-Libs/dxf-cad", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse ASCII or Binary DXF & Compute Bounding Box

```blood
let drawing: dxf_cad.Drawing = dxf_cad.parse_dxf(dxf_bytes)?

// Inspect header and layers
let ver: dxf_cad.AcadVersion = drawing.header.acad_version
let layer_count: u64 = drawing.layers.len()

// Traverse entities
let i: u64 = 0u64
while i < drawing.entities.len() {
    match drawing.entities[i].specific {
        .Line(ln) => {
            let _ = ln.p2.x - ln.p1.x
        },
        .LwPolyline(lp) => {
            let _ = lp.vertices.len()
        },
        _ => (),
    }
    i += 1u64
}

let bounds: Option<dxf_cad.BoundingBox> = drawing.compute_bounds()
```

### Zero-Allocation Streaming Summary (`@budget(max_heap_allocs: 0)`)

```blood
// Count layers, blocks, all 15 entity types, vertices, and 3D bounds without allocating
let summary: dxf_cad.EntitySummary = dxf_cad.scan_entities_summary(dxf_bytes)?

// Or iterate raw code pairs with 0 heap allocations
let it: dxf_cad.AsciiPairIter = dxf_cad.AsciiPairIter.new(ascii_bytes)
while true {
    let .Some(pair) = it.next()? else { break }
    let _ = pair.code
}
```

### Emit Canonical ASCII or Binary DXF

```blood
let d: dxf_cad.Drawing = dxf_cad.Drawing.new()
d.header.acad_version = .Ac1015
d.layers.push(dxf_cad.Layer.new("WALLS"))
d.entities.push(dxf_cad.Entity.on_layer(
    "WALLS",
    .Line(dxf_cad.LineEntity.new(
        dxf_cad.Point3.new(0.0, 0.0, 0.0),
        dxf_cad.Point3.new(100.0, 25.5, 0.0),
    )),
))

let ascii_bytes: Vec<u8> = dxf_cad.write_dxf_ascii(d)?
let binary_bytes: Vec<u8> = dxf_cad.write_dxf_binary(d)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `DxfError` (`line`, `offset`, `kind`) and 17-variant `DxfErrorKind`. |
| `types.blood` | `AcadVersion` (`AC1009`..`AC1032`), `Point3`, `Vec3`, `LwVertex`, `ColorIndex`, `BoundingBox`, `HeaderVars`, `Layer`, `LineType`, `TextStyle`, `ViewEntry`. |
| `code_pair.blood` | Official group-code table (`0..=1071`), format detection, fast exact `parse_ascii_i16`/`i32`/`i64`/`f64`/`parse_hex_u64`, zero-alloc `AsciiPairIter` (`CodePairView`) and `BinaryPairIter` (`BinaryPairView`). |
| `entities.blood` | `EntityCommon`, all 15 entity structs + `EntityType`, `EntityKindTag`, `Entity`, `Block`, `Drawing`, and `Drawing.compute_bounds()`. |
| `parser.blood` | Unified ASCII/Binary `parse_dxf` / `parse_dxf_ascii` / `parse_dxf_binary`, plus zero-alloc `EntityStreamCursor` and `scan_entities_summary`. |
| `writer.blood` | Reusable `DxfWriter` + `write_dxf_ascii` and `write_dxf_binary` with full ASCII/Binary round-trip fidelity. |
| `code_pair_tests.blood` | 12 tests covering ASCII/Binary lexing (R12 & R2000+), group-code ranges, numeric parsers, Windows-1252 fallback, sentinel & truncation errors. |
| `parser_writer_tests.blood` | 16 tests covering `HEADER`, `TABLES`, `BLOCKS`, all 15 entity types, `compute_bounds()`, streaming cursors, error rejection, and full ASCII/Binary round-trips. |
| `property_tests.blood` | 8 tests: 4 `@budget(max_heap_allocs: 0)` proofs (`AsciiPairIter`, `BinaryPairIter`, `EntityStreamCursor`, `scan_entities_summary`) + 4 `std.Tape` property round-trip & zero-trap fuzz tests. |

## Parity vs Upstream (`ixmilia/dxf-rs` `0.6.2`)

| Feature | `dxf` `0.6.2` (Rust) | `dxf_cad` `0.1.0` (Blood) |
|---|---|---|
| ASCII DXF (LF / CRLF, BOM, trimmed codes, preserved string spaces) | Yes (allocates `String` per line + `encoding_rs`) | Yes (**zero-alloc `AsciiPairIter`**, `@budget(max_heap_allocs: 0)`) |
| Binary DXF (22-byte sentinel, pre-R13 1B/3B & R13+ 2B codes) | Yes | Yes (**zero-alloc `BinaryPairIter`**, `@budget(max_heap_allocs: 0)`) |
| Official group codes `0..=1071` + `999` comments | Yes | Yes |
| `HEADER` core variables (`$ACADVER`, `$INSBASE`, `$EXTMIN`/`$EXTMAX`, `$LIMMIN`/`$LIMMAX`, `$MEASUREMENT`, `$INSUNITS`, `$CLAYER`) | Full 200+ header variables | Core 9 CAD variables (unknown `$VARS` skipped cleanly) |
| `TABLES` (`LAYER`, `LTYPE`, `STYLE`, `VIEW`) | All 9 tables | Core 4 tables (`LAYER`, `LTYPE`, `STYLE`, `VIEW`; others skipped cleanly) |
| `BLOCKS` (`BLOCK`..`ENDBLK` + embedded entities) | Yes | Yes |
| Core 15 `ENTITIES` (`LINE`/`3DLINE`, `POINT`, `CIRCLE`, `ARC`, `LWPOLYLINE`, `POLYLINE`/`VERTEX`/`SEQEND`, `3DFACE`, `SOLID`, `TEXT`, `MTEXT`, `INSERT`, `ELLIPSE`, `SPLINE`, `RAY`, `XLINE`) | 40+ entities (incl. Dimensions, Hatch, 3DSolid, ACIS) | 15 core CAD entities (unsupported entities skipped cleanly) |
| Zero-allocation streaming summary (`scan_entities_summary` / `EntityStreamCursor`) | No (full `Drawing` allocation) | Yes (**0 heap allocations**) |
| Canonical ASCII & Binary writer | Yes (`io::Write`) | Yes (`std.bytes.Bytes`, pure `caps: []`) |
| DXB (`AutoCAD DXB 1.0`) legacy binary format | Yes | Not implemented (phase 2) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | No (`uuid/v4` + `chrono` OS deps) | **Yes (`caps: []`, `0 unsafe`, `0` host imports)** |

## Limitations

- **Auxiliary sections (`CLASSES`, `OBJECTS`, `THUMBNAILIMAGE`):** Parsed and skipped cleanly to `ENDSEC`, not materialized into the `Drawing` AST.
- **Advanced entity subclasses:** Dimensions, `HATCH`, `MLEADER`, `IMAGE`, and ACIS `3DSOLID`/`BODY`/`REGION` entities are skipped cleanly without error; full typed support is scoped for phase 2.
- **DXB format:** Only ASCII DXF and Binary DXF are implemented (`AutoCAD DXB 1.0` is out of scope for v0.1.0).
- **In-memory slice input:** Readers operate on `[u8]` for zero-I/O freestanding compatibility.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `dxf` 0.6.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`12853138690263028401`), ABBA interleaving, and `5×` liveness gates. Full harness and all 159 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 158-dxf-cad Benchmark Workload (AutoCAD DXF R2000 Full CAD Drawing Parse)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.508 ms/call | 1.734 ms/call | **Blood 3.41× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2372 KiB | 5404 KiB | -56% |
| **Native ELF binary** (stripped release) | 292.4 KiB | 1059.1 KiB | -72% |
| **Release build time** (cold) | 2.6s | 16.7s | 6.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.764 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 177.7 KiB / **57.3 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 99.4 KiB / **42.0 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (1.06s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.41× faster natively** (`0.508 ms` vs `1.734 ms`) and Blood runs **100% freestanding in WASM32** (`0.764 ms`, `42.0 KiB` `Oz` gz, `0` host imports), whereas `dxf` 0.6.2 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -72% native ELF, and -56% Peak RSS.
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

Independent clean-room pure Blood implementation inspired by [`ixmilia/dxf-rs`](https://github.com/ixmilia/dxf-rs) (`dxf 0.6.2`, MIT). See [`NOTICE.md`](NOTICE.md) and [`LICENSE`](LICENSE) (MIT).
