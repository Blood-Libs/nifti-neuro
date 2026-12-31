# `nifti_neuro` — Pure Blood Zero-Alloc NIH NIfTI-1 & NIfTI-2 Neuroimaging Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/nifti-neuro@v0.1.0 --name nifti_neuro` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, zero-allocation binary codec for the **NIH NIfTI-1 (`348`-byte header)** and
**NIfTI-2 (`540`-byte header)** scientific neuroimaging standards (MRI / fMRI / DTI) in
pure **Blood `v0.0.26`**, inspired by `Enet4/nifti-rs` (`nifti 0.18.0`) and implementing
both `nifti1.h` and `nifti2.h` specifications end-to-end.

## Supported Format Features

- **NIfTI-1 (`348`B) & NIfTI-2 (`540`B) Headers with Auto-Endianness (`header.blood`):**
  - Automatic version (`Nifti1` vs `Nifti2`) and byte-order (`Little` vs `Big`) detection
    from `sizeof_hdr` (`348` / `0x5C010000`, `540` / `0x1C020000`).
  - Full single-file (`"n+1\0"`, `"n+2\0\r\n\x1a\n"`) and detached `.hdr`/`.img` pair
    (`"ni1\0"`, `"ni2\0\r\n\x1a\n"`) support across all official header fields.
  - Zero-copy TLV extension iterator (`ExtensionIter` / `ExtensionView`) reading `esize`,
    `ecode`, and payload slices when `extender[0] != 0`, enforcing 16-byte alignment and
    `NiftiLimits.max_extensions`.
- **All 16 Official `NiftiType` Data Types & Standard Codecs (`types.blood`):**
  - Scalar numeric types: `Uint8`, `Int8`, `Uint16`, `Int16`, `Uint32`, `Int32`, `Uint64`,
    `Int64`, `Float32`, `Float64`.
  - Multi-channel & complex types: `Rgb24`, `Rgba32` (never rescaled per NIfTI spec),
    `Complex64`, `Complex128` (both `re` and `im` rescaled per NIfTI spec), plus wire
    recognition and raw-slice access for `Float128` and `Complex256`.
  - Full enum codecs for `XForm`, `Unit` (`xyzt_units`), `SliceOrder`, `Intent` (47 codes),
    `ExtensionCode`, and MRI `DimInfo`.
- **Spatial Coordinate Transformations (`affine.blood`):**
  - Official NIH Method 2 (`qform_to_mat4`): unit quaternion reconstruction
    `a = sqrt(max(0, 1 - b² - c² - d²))`, `qfac = pixdim[0] < 0 ? -1 : 1`, rotation +
    zoom scaling + translation.
  - Official Method 3 (`sform_to_mat4`) and Method 1 (`base_affine`) fallback, priority
    selector (`best_affine()`), matrix multiplication, 3×3 determinant (`det3()`), and
    `voxel_to_world(i, j, k)`.
- **Zero-Allocation Volume Views & Statistics (`volume.blood`, `@budget(max_heap_allocs: 0)`):**
  - `@derive(Copy)` `NiftiView` (`open_nifti1`, `open_nifti2`, `open_auto`, `open_pair`)
    with Fortran column-major 3D/4D/N-D indexing, linear intensity scaling
    (`raw * scl_slope + scl_inter`, identity when `scl_slope == 0`), zero-copy
    `axial_slice_bytes(z, t)` and `timepoint_bytes(t)`, batch `decode_f32_into` /
    `decode_f64_into`, streaming `ScaledF32Iter` / `ScaledF64Iter`, and zero-alloc
    volumetric statistics `compute_stats()` (`min`, `max`, `sum`, `mean`, `finite_count`,
    `nonzero_count`).
  - Optional `.nii.gz` gzip decompression (`decompress_nii_gz`, `decompress_nii_gz_into`,
    `OwnedNifti.from_bytes`) via `std.compress.gzip` with anti-gzip-bomb `NiftiLimits`.
- **Canonical NIfTI-1 & NIfTI-2 Writers (`writer.blood`):**
  - `Nifti1Writer` and `Nifti2Writer` supporting Little-Endian and Big-Endian serialization,
    16-byte-aligned TLV extensions, all 14 direct voxel types + raw payloads, and optional
    `.nii.gz` gzip output with bit-exact round-trip.

## Parity Coverage vs Upstream (`Enet4/nifti-rs` / `nifti 0.18.0`)

| Capability | `nifti 0.18.0` (Rust) | `nifti_neuro 0.1.0` (Blood) |
|---|---|---|
| NIfTI-1 348B header (`"n+1\0"` & `"ni1\0"`, LE & BE) | Yes | **Yes** |
| NIfTI-2 540B 64-bit header (`"n+2\0\r\n\x1a\n"` & `"ni2\0..."`, LE & BE) | Not implemented | **Full read & write** |
| Auto-endianness detection via `sizeof_hdr` | Via `dim[0] > 7` | **Via `sizeof_hdr` (LE/BE + v1/v2)** |
| TLV extensions (`esize`/`ecode`/`data`) | Heap `Vec<Extension>` | **Zero-copy `ExtensionIter`** |
| All 16 `NiftiType` codes (`u8`..`f64`, `rgb24`/`rgba32`, `complex64`/`128`, `f128`/`c256`) | Yes (`f128`/`c256` raw only) | **Yes (`f128`/`c256` raw + all 14 direct)** |
| `scl_slope` / `scl_inter` scaling (`scl_slope == 0` identity) | Yes | **Yes** |
| `qform` quaternion (Method 2) + `sform` 4×4 (Method 3) + `base_affine` | Optional `nalgebra_affine` feature | **Built-in pure Blood (0 deps)** |
| `.nii.gz` gzip compression & decompression | `flate2` | **Built-in `std.compress.gzip` + anti-bomb limits** |
| Zero-alloc volume views & volumetric stats (`@budget(max_heap_allocs: 0)`) | No (`InMemNiftiVolume` copies into `Vec<u8>`) | **Yes (`NiftiView`, `VolumeStats`, `ScaledF32/64Iter`)** |
| Canonical `.nii` / `.nii.gz` Writer | NIfTI-1 only (requires `ndarray_volumes` + FS) | **In-memory NIfTI-1 & NIfTI-2 LE/BE + TLV + gzip** |
| Purity & freestanding WASM32 | Pure Rust (`default-features = false`) | **`caps: []`, `0 unsafe`, `0` deps, `0` host imports** |

> **Scope note:** `nifti_neuro` is a pure in-memory codec (`caps: []`) with zero filesystem
> calls; callers read/write files or HTTP/WASM byte buffers in their host layer and pass
> `[u8]` slices directly to `NiftiView` / `OwnedNifti`.

## Installation

Add `nifti_neuro` to your `package.blood`:

```blood
Package {
    name: "my_neuro_app"
    src: "."
    deps: [
        Dep { name: "nifti_neuro", git: "https://github.com/Blood-Libs/nifti-neuro", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Volume Inspection, Spatial Affine & Statistics (`0` Heap Allocations)

```blood
let view: nifti_neuro.NiftiView = nifti_neuro.NiftiView.open_auto(nii_bytes)?
let world: nifti_neuro.Vec3 = view.voxel_to_world(16.0f64, 16.0f64, 12.0f64)?
let stats: nifti_neuro.VolumeStats = view.compute_stats()?
let v_mm: f32 = view.get_f32_4d(16u64, 16u64, 12u64, 0u64)?
```

### Reading `.nii.gz` & Writing Canonical NIfTI-1 / NIfTI-2

```blood
let hdr: nifti_neuro.Nifti1Header = nifti_neuro.Nifti1Header.default()
hdr.dim = [3i16, 4i16, 4i16, 2i16, 1i16, 1i16, 1i16, 1i16]
hdr.scl_slope = 0.5f32
hdr.scl_inter = 16.0f32
let w: nifti_neuro.Nifti1Writer = nifti_neuro.Nifti1Writer.new(hdr)
w.set_gzip(true)
w.add_extension(6i32, std.bytes.of_str("TR=2.0s;TE=30ms").view_of())?
let gz_bytes: Vec<u8> = w.write_f32(voxels)?

let owned: nifti_neuro.OwnedNifti = nifti_neuro.OwnedNifti.from_bytes(gz_bytes.view_of())?
let view: nifti_neuro.NiftiView = owned.view()?
```

## Verification & Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `42/42` passing (`failed=0, refused=0`), covering NIfTI-1 LE/BE,
  NIfTI-2 LE/BE, `.nii.gz` round-trip, all 16 `NiftiType` codes, `scl_slope`/`scl_inter`,
  TLV extensions, `qform` (`qfac = +1/-1`) & `sform` 4×4 affines, `@budget(max_heap_allocs: 0)`
  proofs (including on the full 295,328-byte 4D synthetic brain volume), `std.Tape` property
  tests, and zero-trap fuzzing.

## Credits & License

Inspired by [`Enet4/nifti-rs`](https://github.com/Enet4/nifti-rs) (`nifti 0.18.0`,
`MIT OR Apache-2.0`, Eduardo Pinho) and the NIH NIfTI-1 / NIfTI-2 Data Format specifications.
Independent pure Blood implementation licensed under the Apache License, Version 2.0 — see
[LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
