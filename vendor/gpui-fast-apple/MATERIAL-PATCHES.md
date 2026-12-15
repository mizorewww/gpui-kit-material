# gpui-fast-apple source

gpui-fast-apple 0.1.23 as published on crates.io, with the local changes below, recorded by
`scripts/vendor-gpui-fast.py --published 0.1.23`. `SOURCE.json` records the archive's
SHA-256, every upstream file hash and the original and patched hash of each changed
file. The package-level `Cargo.lock` is not vendored.

Released in 0.1.14 (#111, #112, #119). 0.1.23 rebuilt its text system on Zed's newer
one and kept two of them: application fonts in the cascade from their own descriptors
(`AddedFace` in `src/open_type.rs`) and color glyphs found from the font's tables, which
the Gallery's conformance emoji font (`NotoColorEmoji-Probe-sbix.ttf`) needs. It lost
the other two, which are patched here again (the published 0.1.23 fails its own
`fast::text_system` test `fonts_without_an_m_load_and_lay_out_their_script`):

- `src/text_system.rs`, `load_family`: fonts without an `m` glyph load again (most
  fonts for scripts other than Latin, and Noto Emoji). gpui-fast measures `em` through
  fallback shaping since 0.1.14, so nothing needs the `m`.
- `src/text_system.rs`, `add_fonts`: fonts chosen for requests with fallbacks are
  forgotten when fonts are added, so their next request builds a cascade that holds a
  font only now added. They get new font IDs; the old IDs stay valid for lines already
  laid out.

Released in 0.1.19 and no longer patched here: the `runtime_shaders` dead-code warning
in `src/fast/rounded_clip_shader.rs` (upstream now compiles `stage` only without that
feature).

Local, test only:

- `tests/font_fallback.rs` (added, `[[test]]` in `Cargo.toml`): application
  fallback, cascade rebuild and sbix glyphs with the Gallery's fonts.