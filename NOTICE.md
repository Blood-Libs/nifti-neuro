# NOTICE

`nifti_neuro` (`Blood-Libs/nifti-neuro`) is an independent, clean-room pure Blood
implementation of the NIH NIfTI-1 (`348`-byte header) and NIfTI-2 (`540`-byte header)
scientific neuroimaging binary standards for MRI, fMRI, and DTI volumetric datasets,
featuring zero-allocation streaming volume views, spatial affine transformations
(`qform` quaternion Method 2 & `sform` Method 3), TLV extensions, `.nii.gz` support,
volumetric statistics, and canonical NIfTI-1 & NIfTI-2 writers.

## Upstream Reference Studied

- **Project:** `Enet4/nifti-rs` (crate `nifti` `0.18.0`)
  - **Repository:** <https://github.com/Enet4/nifti-rs>
  - **Published Crate Commit SHA (`0.18.0`):** `3808ab0c920eaa0e7f4296d2437cde241bac1ff4`
  - **Repository HEAD Studied (`0.18.1-alpha.0`):** `66bf9884ff5eaaa8b78485c2f112fbc9dfa28bc3`
  - **Original Author & Copyright:** Copyright 2017–2026 Eduardo Pinho (`enet4mikeenet@gmail.com`)
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **NIH NIfTI-1.1 Data Format Specification (`nifti1.h`, Neuroimaging Informatics Technology Initiative):**
  - 348-byte binary header (`sizeof_hdr == 348`, Little-Endian & Big-Endian auto-detection),
    magic codes `"n+1\0"` (single `.nii`) and `"ni1\0"` (detached `.hdr`/`.img` pair),
    4-byte extender frame, 16-byte-aligned TLV extensions (`esize`/`ecode`/`edata`),
    Fortran column-major N-D (`1..=7`) voxel layout, linear intensity scaling
    (`scl_slope` / `scl_inter`, with `scl_slope == 0` identity rule), Method 1 / Method 2
    (`qform` quaternion + `qfac`) / Method 3 (`sform` 4×4) coordinate mappings, and all
    official `NIFTI_TYPE_*`, `NIFTI_XFORM_*`, `NIFTI_UNITS_*`, `NIFTI_SLICE_*`,
    `NIFTI_INTENT_*`, and `NIFTI_ECODE_*` codes.
- **NIH NIfTI-2 Data Format Specification (`nifti2.h`):**
  - 540-byte 64-bit binary header (`sizeof_hdr == 540`, Little-Endian & Big-Endian
    auto-detection), 8-byte magic codes `"n+2\0\r\n\x1a\n"` and `"ni2\0\r\n\x1a\n"`,
    64-bit dimensions (`i64[8]`), 64-bit `vox_offset`, `f64` spacings/scaling/transforms,
    and 16-byte-aligned TLV extensions (`vox_offset >= 544`).

This repository contains no code copied verbatim from any upstream crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed
under the Apache License, Version 2.0 (see `LICENSE`).
