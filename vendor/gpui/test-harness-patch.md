# Vendored test harness repairs

Source: the published Apache-2.0 official `gpui` 0.3.0 package (`SOURCE.json`, Zed
`531fd5df`; carried over from `gpui-pre` 0.3.16, whose files it shared).
Test-only; no runtime behavior changes.

- `src/svg_renderer.rs`: the SVG tests `include_bytes!` fonts from
  `../../../assets/fonts/...`, a Zed monorepo path absent from the published
  archive. They now read `tests/fonts/...`; the fonts are restored from the
  Zed revision `gpui-pre` 0.3.16's manifest recorded (`zed-rev`), with licenses and
  hashes in `tests/fonts/README.md`.
- `src/style.rs` is no longer patched: its tests use `#[test]` instead of
  Zed's unpublished `#[perf]`.
- `Cargo.toml.orig` is not retained; `Cargo.toml` is the normalized published
  manifest.
