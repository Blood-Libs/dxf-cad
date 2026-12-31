# Changelog

All notable changes to `dxf_cad` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `DxfError` carrying 1-indexed ASCII `line`, byte `offset`,
    and 17 structured `DxfErrorKind` variants with zero heap allocations on success and error paths.
- **Zero-allocation ASCII & Binary code-pair lexers (`code_pair.blood`):**
  - Official AutoCAD DXF group-code table (`0..=1071`, including `999` comments) via `group_value_type`.
  - Format auto-detection (`detect_format`, `has_full_binary_sentinel`) for the 22-byte
    `"AutoCAD Binary DXF\r\n\x1A\0"` sentinel.
  - `@derive(Copy)` `AsciiPairIter` + `CodePairView` supporting LF/CRLF, UTF-8 BOM, whitespace-trimmed
    integer group codes, preserved string spaces, `rewind`, and exact single-rounding IEEE-754
    `parse_ascii_f64` (with `std.num.parse_f64_bytes` fallback) plus `parse_ascii_i16`/`i32`/`i64`
    and `parse_hex_u64`.
  - `@derive(Copy)` `BinaryPairIter` + `BinaryPairView` supporting both pre-R13 (`AC1009`,
    1-byte/`255`+`i16` group codes, 2-byte booleans) and post-R13 (`AC1012`–`AC1032`, 2-byte LE
    group codes, 1-byte booleans) with zero heap allocations.
  - UTF-8 fast-path string decoding with `std.text.from_windows_1252` fallback for legacy R12–R2004 files.
- **CAD 2D/3D data model (`types.blood`, `entities.blood`):**
  - `AcadVersion` (`AC1009`..`AC1032`), `Point3`, `Vec3`, `LwVertex`, `ColorIndex`, `BoundingBox`,
    `HeaderVars`, `Layer`, `LineType`, `TextStyle`, `ViewEntry`, `EntityCommon`, `Block`, `Drawing`,
    and `Drawing.compute_bounds()`.
  - All 15 core CAD entities: `LINE` (`3DLINE`), `POINT`, `CIRCLE`, `ARC`, `LWPOLYLINE`,
    `POLYLINE`/`VERTEX`/`SEQEND`, `3DFACE`, `SOLID`, `TEXT`, `MTEXT`, `INSERT`, `ELLIPSE`,
    `SPLINE`, `RAY`, and `XLINE`.
- **Parser & zero-alloc streaming scanner (`parser.blood`):**
  - Unified `parse_dxf`, `parse_dxf_ascii`, and `parse_dxf_binary` with smart entity/vertex
    pre-allocation and safe skipping of `CLASSES`/`OBJECTS`/`THUMBNAILIMAGE` and unknown entities.
  - Zero-allocation `EntityStreamCursor` and `scan_entities_summary` (counting layers, blocks,
    all 15 entity types, vertices, and streaming 3D bounding-box extents).
- **Canonical ASCII & Binary DXF writers (`writer.blood`):**
  - `DxfWriter`, `write_dxf_ascii`, and `write_dxf_binary` (supporting both R12 1-byte and
    R13+ 2-byte Binary DXF) with exact `write -> parse -> eq` round-trip fidelity.
- **Verification suite (36 tests):**
  - 12 lexer & numeric tests (`code_pair_tests.blood`), 16 parser/model/writer/round-trip/error
    tests (`parser_writer_tests.blood`), and 8 zero-alloc `@budget(max_heap_allocs: 0)` proofs +
    `std.Tape` property round-trip & zero-trap fuzz tests (`property_tests.blood`).
