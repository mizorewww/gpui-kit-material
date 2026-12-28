# gpui-fast source

`gpui-fast` 0.1.25 as published on crates.io, with the local changes below, recorded by
`scripts/vendor-gpui-fast.py --published 0.1.25`. `SOURCE.json` records the archive's
SHA-256, every upstream file hash and the original and patched hash of each changed
file. The package-level `Cargo.lock` is not vendored. The other gpui-fast crates
(`-macos`, `-linux`, `-windows`, `-wgpu`, `-web`, `-platform`, `-macros`) come from
crates.io 0.1.25 unchanged.

Released in 0.1.15 and no longer patched here: a `measure_all` list measured over later
frames after a width change (#129, upstream's `src/fast/list_measure.rs`).

Released in 0.1.14 and no longer patched here (each was a Material PR):
wheel at its scroll limit (#104), released entities in a spliced view (#106),
hover freeze for listeners (#105), `record_entities_accessed` by what entered and
left (#114), `em` metrics through fallback shaping (#115), lazy tab-stop index
(#113, upstream's `src/fast/tab_stop.rs`; `src/tab_stop.rs` is unused upstream code).

Released in 0.1.19 and no longer patched here: `src/profiler.rs` and
`src/profiler/journal.rs` use `try_update` in place of the deprecated `fetch_update`.

Released in 0.1.22 and no longer patched here: `src/style.rs`'s tests use `#[test]`
instead of the unpublished `#[perf]`.

Released in 0.1.24 and no longer patched here: splicing around views that read a scroll
offset (`src/fast/splice.rs`). 0.1.24 draws a view from last frame around its rebuilt
views when the offsets the kept parts read are unchanged, and checks them again after
each gap, retrying through ordinary drawing if a gap moved one; the two tests this
workspace added for it (`an_offset_reader_kept_after_a_gap_leaves_the_view_around_them_spliced`,
`an_offset_set_by_a_gap_rebuilds_a_kept_reader_after_it`) pass on its code unchanged, and
its own tests cover both cases.

Test repair, still needed on 0.1.25: `src/profiler/hang.rs`'s
`slow_views_are_journaled_with_their_own_time` takes the draw that contains the slow views
rather than the last one. 0.1.23 runs it on the test clock with exact timings, but
`add_window_view` already draws the window, so the test's own draw replays the retained
views without their work and records no layout time; the published 0.1.23 crate fails it
on its own (`cargo test -p gpui --features profiler,test-support --lib slow_views` at tag
`v0.1.23`). The exact timing assertions are unchanged.

No API is added or changed.

Test harness: `src/svg_renderer.rs` and
`tests/fonts/` (fonts the package omits), `examples/image/` (a fixture a
`src/platform.rs` test reads), `test_fonts/GpuiTestColor.ttf`, `GpuiTestColorV1.ttf` and
their generator `make_test_color_font.py` (from gpui-fast's `crates/gpui/test_fonts` at tag
`v0.1.23`, `ed8ed0b1`; 0.1.25's package still omits them), which `src/text_system/font_face_info.rs`'s tests read, as they
read Lilex from `tests/fonts/` instead of the monorepo's `assets/fonts/`, and
`src/executor.rs`, whose `Send`/`Sync` checks are written out instead of using
`static_assertions`, a dev-dependency the published package does not declare (declaring
one would keep Cargo from testing this crate outside its workspace).

Behavior, not yet released upstream: `src/text_system/line_layout.rs`,
`src/text_system/line_wrapper.rs` hang a space that overflows after content
instead of starting the next wrapped row with it (`vendor/gpui-pre/hanging-space-patch.md`; zed-industries/zed#66644).
Since 0.1.22 the multi-line truncation that replicates the wrapping walks graphemes, so
its hanging-space check tests for a `" "` grapheme.
`src/fast/layers/wheel_latch.rs` (new), `src/elements/div.rs`, `src/elements/list.rs`,
`src/fast/layers/input.rs`, `src/fast/layers/mod.rs`: nested scroll containers (0.1.23's
`fast::page_wheel` scrolls by pages, not by container, so it does not replace this; a page
step counts as a line step here, a discrete wheel). Every
container under the pointer moved by the same wheel, so a list inside a scrolling page
moved with the page. The innermost container the wheel moves now takes the event, and
the scroll containers around it leave it alone (the event still propagates, so other
wheel listeners, a container's own `on_scroll` among them, hear it); it keeps
the gesture at the same pointer position while a trackpad's fingers are down, and after
they lift, or for a mouse wheel, while events keep coming less than 250 ms apart (by the
executor's clock), until a new touch: at its end it holds the rest of the swipe and its
momentum instead of handing them to the page, and a page scrolling under a still pointer
is not taken over by a list that comes under it. The containers under the pointer note
themselves in the capture phase, so a container knows whether the one keeping the
gesture is among them. A container scrolling on one axis takes only a wheel going mainly
along it; one going mainly across it (a vertical swipe over a horizontal strip, even with
a little sideways movement) moves it as before without taking the event, so the page
scrolls too. Tests: `src/fast/tests/wheel_latch.rs`. Three of 0.1.24's tests in
`src/fast/tests/layers_lists.rs` (`a_reparented_list_scrolled_by_the_wheel_draws_its_new_rows`,
`wheel_after_nested_registration_expires`, `a_nested_list_wheel_handler_repaints_a_sibling_scroll_layer`)
wheel a page until a list inside it comes under the pointer and expect the next event of
that burst to move the list; here the burst stays the page's, so each advances the test
clock by `LATCH_IDLE` first, which makes that wheel a new gesture. Their assertions are
unchanged. The upstream backend (`gpui-pre`) keeps
upstream's wheel behavior.
