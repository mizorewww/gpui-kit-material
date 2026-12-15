# Source

This directory vendors official `gpui_platform_apple` 0.3.0 from crates.io
(<https://crates.io/crates/gpui_platform_apple/0.3.0>, Zed `531fd5df`), the Apple
platform of the `gpui` that Kit 1.0 builds on by default. The patches below carried over
from `gpui-pre-apple` 0.3.16 unchanged; its text system was the same.

Published archive SHA-256:
`40c66e5c761edd470af0006b280667165bc660767e4baf1f426eed6315ee7c52`.
The upstream Apache 2.0 license is retained in `LICENSE-APACHE`. Unlike
`gpui-pre-apple`, the archive has no nested `vendor/gpui` source.

`SOURCE.json` records every original file hash and the original and patched
hash of each changed or added file. The archive's `.cargo_vcs_info.json` names the
revision, recorded there and not vendored. The library is `gpui_platform_apple`, as
`tests/font_fallback.rs` names it.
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
- No longer patched: since `gpui-pre-apple` 0.3.16 it detects color-bitmap glyph support once per font ID
  from a `COLR`, `CBDT` or `sbix` table itself, which covers the local `sbix`
  detection the Gallery's conformance emoji font needed.
