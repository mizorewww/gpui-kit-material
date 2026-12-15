# em metrics for fonts without `m`

Source: the published Apache-2.0 official `gpui` 0.3.0 package (`SOURCE.json`, Zed
`531fd5df`; carried over from `gpui-pre` 0.3.16, whose files it shared).
File: `src/text_system.rs`. `gpui-fast` carries the same change.

`TextSystem::em_width` and `em_advance` (used for `ch` and `em`) measure `m`
through platform fallback shaping when the font has no `m` glyph, instead of
failing for valid non-Latin fonts; Latin-font metrics are unchanged. This pairs
with `gpui_platform_apple` no longer refusing to load fonts without an `m` glyph
(`tests/font_fallback.rs` there).
