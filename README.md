# `nifti_neuro` — Pure Blood Zero-Alloc NIH NIfTI-1 & NIfTI-2 Neuroimaging Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/nifti-neuro/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/nifti-neuro/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/nifti-neuro@v0.1.0 --name nifti_neuro`
> **Docs & Benchmarks:** [blood-libs.github.io/nifti-neuro/](https://blood-libs.github.io/nifti-neuro/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.056 ms | 0.184 ms | **Blood 3.29× faster** |
| WASM32 `Oz` gz | 3.7 KiB | 13.8 KiB | -73% |
| Native ELF / RSS | 151.0 KiB / 1896 KiB | 316.4 KiB / 2732 KiB | -52% ELF |
| LLVM Tests | 42/42 passed (1.29s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `nifti` 0.18.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`8478759505233592195`), ABBA interleaving, and `5×` liveness gates. Full harness and all 246 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 238-nifti-neuro Benchmark Workload (NIH NIfTI-1 / NIfTI-2 Scientific Neuroimaging Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.056 ms/call | 0.184 ms/call | **Blood 3.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1896 KiB | 2732 KiB | -31% |
| **Native ELF binary** (stripped release) | 151.0 KiB | 316.4 KiB | -52% |
| **Release build time** (cold) | 2.3s | 5.8s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.058 ms/call | 0.064 ms/call | **Blood 1.11× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 13.1 KiB / **5.1 KiB** | 44.7 KiB / 14.6 KiB | -65% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 6.8 KiB / **3.7 KiB** | 36.4 KiB / 13.8 KiB | -73% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=42 executed=42 passed=42 failed=0 skipped=0 refused=0` (1.29s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.29× faster natively** (`0.056 ms` vs `0.184 ms`) and **Blood is 1.11× faster in WASM32** (-73% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -31% Peak RSS.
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

Inspired by [`Enet4/nifti-rs`](https://github.com/Enet4/nifti-rs) (`nifti 0.18.0`,
`MIT OR Apache-2.0`, Eduardo Pinho) and the NIH NIfTI-1 / NIfTI-2 Data Format specifications.
Independent pure Blood implementation licensed under the Apache License, Version 2.0 — see
[LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
