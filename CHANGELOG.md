# Changelog

All notable changes to `nifti_neuro` (`Blood-Libs/nifti-neuro`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Wire Constants & Endian Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `NiftiError`, `Endianness` (`Little` / `Big`),
    `NiftiVersion` (`Nifti1` / `Nifti2`), `NiftiKind` (`SingleFile` / `HeaderPair`),
    `NiftiLimits` (anti-gzip-bomb `max_decompressed_bytes`, `max_extensions`, `max_voxels`),
    checked `u64` arithmetic, 16-byte extension alignment helpers, LE/BE scalar loaders and
    encoders, and `is_gzip` detection.
- **Official NIH NIfTI Enumerations & Multi-Channel Types (`types.blood`):**
  - All 16 official `NiftiType` codes (`Uint8`, `Int8`, `Uint16`, `Int16`, `Uint32`, `Int32`,
    `Uint64`, `Int64`, `Float32`, `Float64`, `Rgb24`, `Rgba32`, `Complex64`, `Complex128`,
    `Float128`, `Complex256`), `XForm`, `Unit` (`xyzt_units` packing/unpacking), `SliceOrder`,
    all 47 `Intent` codes, `ExtensionCode`, `DimInfo`, `Rgb24`, `Rgba32`, `Complex64`, and
    `Complex128`.
- **NIfTI-1 (`348`B) & NIfTI-2 (`540`B) Headers & TLV Extensions (`header.blood`):**
  - Complete `Nifti1Header` and `Nifti2Header` structs with automatic LE/BE and v1/v2 detection
    via `sizeof_hdr`, unified `NiftiMeta` fast parser, and zero-copy `ExtensionView` /
    `ExtensionIter` (`esize`/`ecode`/`data`).
- **Spatial Affine Transformations (`affine.blood`):**
  - `Vec3`, `Mat4`, Method 2 `qform_to_mat4` (`a = sqrt(max(0, 1 - b^2 - c^2 - d^2))`,
    `qfac = pixdim[0] < 0 ? -1 : 1`), Method 3 `sform_to_mat4`, Method 1 `base_affine`,
    `best_affine()`, `det3()`, `Mat4.mul`, and `voxel_to_world(i, j, k)`.
- **Zero-Allocation Volume Views, `.nii.gz` & Volumetric Statistics (`volume.blood`):**
  - `@derive(Copy)` `NiftiView` (`open_nifti1`, `open_nifti2`, `open_auto`, `open_pair`) with
    Fortran column-major 3D/4D/N-D indexing, `scl_slope`/`scl_inter` linear intensity scaling
    (`scl_slope == 0` identity), zero-copy `axial_slice_bytes` and `timepoint_bytes`, batch
    `decode_f32_into`/`decode_f64_into`, `ScaledF32Iter`/`ScaledF64Iter`, zero-alloc
    `VolumeStats` (`compute_stats`), and `.nii.gz` decompression via `std.compress.gzip`.
- **Canonical NIfTI-1 & NIfTI-2 Writers (`writer.blood`):**
  - `Nifti1Writer` and `Nifti2Writer` supporting LE & BE output, 16-byte-aligned TLV
    extensions, all 14 direct voxel types + raw volumes, and optional `.nii.gz` compression
    with bit-exact round-trip.
- **Verification Suite (`header_affine_tests.blood`, `volume_writer_tests.blood`, `property_tests.blood`):**
  - 42 BIR VM tests covering NIfTI-1 & NIfTI-2 LE/BE, upstream ground-truth header & affine
    vectors, `.nii.gz` round-trips, all 16 datatypes, `scl_slope`/`scl_inter`, TLV extensions,
    `@budget(max_heap_allocs: 0)` proofs (including the full 295,328-byte 4D synthetic brain
    volume), `std.Tape` property tests, and zero-trap fuzzing.
