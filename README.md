# Canvas

[Korean](README.ko.md)

Canvas is the Vulkan renderer and Wayland client used by Jihoop GUI and the
Jway Vulkan compositor. A small drawing program needs only this package.
It includes shapes, clipping, textures, input and presentation. GUI provides
text and widgets. Jway runs the display server.

## Try it

With Jihoop 0.26.0 on Linux and a Vulkan 1.1 driver, run the commands below.
The interactive example also needs a Wayland session. Move the pointer over
the tiles or use the arrow keys or Space. F11 toggles fullscreen. Escape
leaves fullscreen or quits from a window.

```sh
jihoop build
out/canvas --offscreen
out/canvas
```

For a dependency, add this entry to `dependencies()` in `project.jhp` and run
`jihoop fetch`. [The tile example](examples/regions.jhp) shows a complete loop.

```jihoop
git("canvas", "https://github.com/jihoop-lang/canvas.git", branch("main")),
```

```jihoop
import canvas as c

fn frame(w: *c.Window, old: c.Rect, current: c.Rect) -> bool {
    c.clear(w, 0x121824) &&
    c.rounded(w, current, 8, 0xffaa55) &&
    c.damage(w, old) && c.damage(w, current) &&
    c.present(w)
}
```

## Drawing and presentation

On Wayland, call `set_fullscreen(w, on)`, `set_maximized(w, on)` or
`request_minimize(w)` on an open window. A true result means the request
was sent. The compositor decides whether to grant it. Closed and offscreen
windows return false.

Read `w.fullscreen` and `w.maximized` after `open` and on `Redraw`. These
flags reflect the compositor's latest configuration. Both can be true.
Changes trigger `Redraw` even at the same size. When restoring a window,
Canvas uses the previous size for each dimension the compositor leaves
unspecified. Wayland does not report whether a window is minimized.

- Start with a zeroed `Window`. Call `open` or `offscreen`, then `clear`,
  describe the complete scene and `present`. Pair each `clip` or `round_clip`
  with `unclip`. `read_pixels` returns borrowed, tightly packed premultiplied
  BGRA8. Copy it before the next frame, resize or `close`.
- Coordinates use logical pixels and half-open rectangles. A scale of 120 is
  100%. Each call to `damage` between clear and present adds a region that
  might have changed. Include the old and new bounds, shadows and any
  background changes. Omit all calls for a full repaint. A zero-sized box
  explicitly declares no change. Out-of-range coordinates fail. Clipping,
  outward rounding and conservative merging happen in device pixels.
- Each output remembers what it missed while another slot was in use. New
  slots and resizes repaint in full. After a failed submission the next
  frame starts fresh. The compositor receives only the visible change.
  `stats(w)` reports the last successful frame. Compare `damage_pixels` with
  `render_pixels` and `full`. `copy_bytes` counts the output transfer plus
  `shm_bytes` copied to the Wayland slot. `upload_bytes` counts user texture
  uploads since clear, excluding glyph masks. `frame_ns` measures elapsed time
  from clear to submission completion, including any buffer wait.
  `visible_damage(w)` and `buffer_repair(w)` return copies of the physical
  rectangles used in that frame. With `var region = c.visible_damage(w)`,
  use `for box in c.rectangles(&region)` to visit the populated entries.
  The slice borrows the region. Keep the region alive while iterating.
- Use `upload_bgra` for allocation or resize. Before drawing a reused texture,
  call `upload_bgra_region` with a full tightly packed image and a rectangle
  in **source pixels**. Only that rectangle is uploaded. Never update a
  texture referenced by the current frame. Release images with `free_image`.
  Cropping a texture and declaring destination damage are separate operations.
- Presentation prefers compatible linear DMA-BUFs and falls back to SHM.
  Set `JIHOOP_GUI_SHM=1` to request SHM. A compositor using `export_dmabuf`
  and `present_dmabuf` must wait for release before reusing either slot.
  Close exported descriptors and keep sampled buffers alive through drawing.

## Input

`poll_with_fds` multiplexes caller-owned descriptors with input. For typed text,
enable `enable_keyboard` (libxkbcommon) and optionally `enable_text_input`.
Handle `Preedit` and `Commit` separately. Use `enable_raw_keyboard` to forward
physical presses and releases, or `enable_dual_keyboard` for `Scan` followed
by a translated `Stroke` when one exists. Repeats only produce `Stroke`.
Do not forward both events as input to the same application.

## Checks

```sh
jihoop test --list
jihoop test damage wayland/dual wayland/damage
jihoop test render/regions render/upload
```

The last command needs Vulkan. Optional `abi/layout` needs a C compiler and
Vulkan headers. `shaders` uses spirv-val. The library has no C build step.

[Apache License 2.0](LICENSE)
