# Source

This directory vendors `gpui-pre-apple` 0.3.16 from crates.io:
<https://crates.io/crates/gpui-pre-apple/0.3.16>.

Published archive SHA-256:
`6e1d3d68f8d9ce1558d054012c8585c586a210e27d8b2049fccdcc821cf9db5a`.
The upstream Apache 2.0 license is retained in `LICENSE-APACHE`. The nested
`vendor/gpui` source is part of the published crate and supplies Metal shader
build definitions.

`SOURCE.json` records every original file hash and the original and patched
hash of each changed or added file. The archive ships no `.cargo_vcs_info.json`.
The package-level `Cargo.lock` is not retained; the workspace lockfile owns
resolution.

Text patches (`src/text_system.rs`, `src/open_type.rs`, added
`tests/font_fallback.rs`; `Cargo.toml` adds the `font_fallback` `[[test]]`):

- Fonts without an `m` glyph are no longer skipped at load (valid non-Latin
  fonts); GPUI measures `em`/`ch` through fallback instead.
- App-private fallback fonts are placed in the CoreText cascade from their
  concrete descriptors, in declared order, and previously selected fonts get
  their cascades rebuilt after a later font registration without dropping font
  IDs still used by shaped frames.
- No longer patched: 0.3.16 detects color-bitmap glyph support once per font ID
  from a `COLR`, `CBDT` or `sbix` table itself, which covers the local `sbix`
  detection the Gallery's conformance emoji font needed.
