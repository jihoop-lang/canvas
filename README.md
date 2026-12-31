# Canvas

[Korean](README.ko.md)

Canvas is the Vulkan renderer and Wayland client used by Jihoop GUI and the
Jway Vulkan compositor. A small drawing program needs only this package.
It includes shapes, clipping, textures, input and presentation. GUI provides
text and widgets. Jway runs the display server.

## Try it

With Jihoop 0.30.0 on Linux and a Vulkan 1.1 driver, run the commands below.
The interactive example also needs a Wayland session. Move the pointer over
the tiles or use the arrow keys or Space. F11 toggles fullscreen. Escape
leaves fullscreen or quits from a window.

```sh
jihoop build
out/canvas --offscreen
out/canvas --snapshot out/tiles.bmp
out/canvas
```

## Upload RGBA8 pixels

`image_rgba` uses the [same checked arithmetic](pixels.jihoop) as GUI's
glyph compositor. It converts straight RGBA8 to premultiplied BGRA8 before
texture filtering. A channel of 255 at half coverage (128) becomes 128.
For already premultiplied BGRA8 use `upload_bgra` directly.

`jihoop test --offline package/pixels` checks all 65,536 channel and alpha
pairs against integer division. With a Vulkan device, `render/pixels`
uploads the same range of values from an unaligned source and checks the
actual readback. Replay the [four proofs](tests/pixels.jihoop) independently
for rounded division, the factored multiplier, channel bounds and the two
coverage endpoints.

```sh
jihoop test --offline render/pixels
jihoop check --offline --cubical-proof out/pixels.jcube tests/pixels.jihoop
jihoop check --offline --cubical-goals out/pixels.jgoals tests/pixels.jihoop
jproof out/pixels.jcube out/pixels.jgoals
```

### Time the CPU conversion

Run `jihoop run --offline -O3 testing/scalar.jhp` for the integer division
reference and `jihoop run --offline -O3 testing/channels.jhp` for the
[checked channel function](pixels.jihoop). The first file also works with
Jihoop 0.29.0. Each trial converts ten 1920 × 1080 frames from an unaligned
address. The harness checks every output byte outside the timed section.

On one shared x86-64 Linux host, the median of 11 trials was 112.6 ms for
division with Jihoop 0.29.0. With Jihoop 0.30.0 it was 128.6 ms for division
and 104.3 ms for the checked multiplication. These figures cover only the
CPU loop. GPU transfers and presentation take additional time.

## Save a frame

`out/canvas --snapshot out/tiles.bmp` saves the second frame of the tile
example without opening a window. The file contains the whole 780 × 540
picture even though only two tiles changed.

![A warm orange tile in the fifth row of a dark blue grid](examples/tiles.png)

With `import canvas as c`, draw a frame, balance the clips and call
`c.capture(&w, "frame.bmp")`. The path suffix does not affect the format.
Canvas writes the physical pixels in top-down BMP order directly from
the BGRA8 readback, without a second full-frame copy. BMP viewers may
ignore the alpha byte in this 32-bit format.

The function returns `false` if the frame is unavailable or saving fails.
It writes a private file in the same directory and replaces the destination
only after a successful write and close. Encoders can share this behavior
with `import canvas.snapshot` and `snapshot.publish(path, emit)`. The
callback borrows a file descriptor and returns `true` for a complete image.
Leave closing the descriptor to `publish`.

Run `jihoop test snapshots/pixels snapshots/tiles` to check the saved pixels.

## Compare two snapshots

With Jihoop 0.30.0, [changes](examples/changes.jihoop) compares two
saved Canvas frames without loading Vulkan or opening a display.

```sh
jihoop build changes --offline -O3
out/changes before.bmp after.bmp
jihoop test --offline -O3 checked
```

The five numbers are the changed pixel count, left, top, width and height
in physical pixels. For example, `2 1 0 2 2` means two pixels changed
inside a 2 × 2 box at (1, 0). Alpha changes count. Matching frames print
`0 0 0 0 0`. A successful comparison exits with status 0, bad arguments
with 1 and an unreadable or incompatible pair with 2. Files must use
Canvas's top-down BGRA8 layout, have equal dimensions and fit the checked
file reader's 16 MiB limit per file.

The [library](changes.jihoop) checks the headers before borrowing two
pixel windows. `changes` needs only the `State` effect. The `coversPixel`
proof checks that updating either axis includes the new pixel and
preserves the prior interval. Replay the proof independently after
building the command.

```sh
jihoop check --offline --cubical-proof out/changes.jcube changes.jihoop
jihoop check --offline --cubical-goals out/changes.jgoals changes.jihoop
jproof out/changes.jcube out/changes.jgoals
```

With Vulkan available, run `jihoop test --offline snapshots/changes` to
compare two frames rendered at 200% scale against the reported damage.

## Add Canvas to a project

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

## Window identity

After `open`, call `c.set_app_id(w, "org.example.Editor")` before the first
`present`. This lets the compositor group windows and apply placement rules
as soon as the first buffer appears. Use the name of your desktop entry
without `.desktop`. The default remains `io.github.jihoop-lang.gui`.

Call `c.set_title(w, "Notes — draft.txt")` to update the title without a
redraw. Both calls take a `str` and send it immediately. They return false
for a closed or offscreen window, invalid UTF-8, an embedded NUL or more
than 4,000 bytes. The title can be empty. The application ID cannot.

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
  BGRA8. Treat it as read-only and copy it before the next frame, resize
  or `close`. For Wayland SHM, call `read_pixels` after `present` to use the
  complete submitted frame without another render or a separate readback
  buffer. Reading mid-frame takes a separate snapshot.
- Coordinates use logical pixels and half-open rectangles. A scale of 120 is
  100%. Each call to `damage` between clear and present adds a region that
  might have changed. Include the old and new bounds, shadows and any
  background changes. Canvas keeps up to 16 disjoint rectangles. It can
  split crossing strips to skip their empty corners and combine nearby
  updates when the list fills. The reported area includes any extra pixels
  covered by these merges. Omit all calls for a full repaint. A zero-sized
  box explicitly declares no change. Out-of-range coordinates fail. Clipping,
  outward rounding and conservative merging happen in device pixels.
- If the preferred Wayland scale would make either buffer edge exceed 8,192
  pixels, Canvas keeps the logical window size and reduces `Window.scale`
  until the buffer fits. It uses whole multiples of 100% without a viewport
  and restores the preferred scale as soon as it fits. An explicit
  `resize_offscreen` beyond the limit fails and leaves the size unchanged.
- A clip may extend beyond the window, for example around a long scrolling
  view. Origins can range from −1,048,576 to 1,048,576 and each extent can
  reach 1,048,576 **logical** pixels at any scale. `round_clip` keeps the
  corners of the original rectangle as the view scrolls.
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
- Pass both endpoints to `line`, even when a path continues off screen.
  Canvas trims long segments before rendering and skips those that miss
  the rectangular clip expanded by the stroke radius and antialiasing margin.
- Use the original destination rectangle when panning a large gradient or
  zoomed image. Canvas keeps its sampling coordinates when clipping the
  destination to the viewport.
- Use `upload_bgra` for allocation or resize. Before drawing a reused texture,
  call `upload_bgra_region` with a full tightly packed image and a rectangle
  in **source pixels**. Only that rectangle is uploaded. Never update a
  texture referenced by the current frame. Release images with `free_image`.
  Cropping a texture and declaring destination damage are separate operations.
- Start a transparent frame with `clear_alpha(w, 0, 0.0)`. For a translucent
  background, pass ordinary RGB and an opacity between 0 and 1. For example,
  `clear_alpha(w, 0x800000, 0.5)` produces premultiplied BGRA8 bytes
  `00 00 40 80`. Invalid opacity leaves the current frame alone.
  `clear(w, rgb)` is equivalent to `clear_alpha(w, rgb, 1.0)`.
- Wayland uses ARGB8888 for translucent frames and XRGB8888 for opaque
  frames. A format change triggers a full repaint. A translucent window
  can use linear AR24 DMA-BUFs when supported and SHM otherwise.
  When importing an offscreen export, set the plane's `alpha` flag to
  true to sample its alpha channel. `render/alpha` exercises readback
  and compositing with a second canvas.
- Presentation prefers compatible linear DMA-BUFs and falls back to SHM.
  Set `JIHOOP_GUI_SHM=1` to request SHM. A compositor using `export_dmabuf`
  and `present_dmabuf` must wait for release before reusing either slot.
  Close exported descriptors and keep sampled buffers alive through drawing.

## Clipboard

On Wayland, call `copy_text(w, data, bytes)` in response to a key or button
event. Canvas copies up to `CLIPBOARD_LIMIT` bytes (256 KiB) of UTF-8 before
returning. A paste that the compositor already requested keeps that selection,
even if you copy again before the application processes the request.

If `request_paste(w)` returns true, keep polling for `Clipboard(data, bytes)`.
Only one paste can be pending per window. Use the byte count and copy the
result before starting another paste if you need to keep it.

## Input

`poll_with_fds` multiplexes caller-owned descriptors with input. For typed text,
enable `enable_keyboard` (libxkbcommon) and optionally `enable_text_input`.
Handle `Preedit` and `Commit` separately.

When a Compose table is available, Canvas uses the locale from `LC_ALL`,
`LC_CTYPE` or `LANG`, in that order. On a US International keyboard, press
the apostrophe key and then `e` to get a single `Stroke` for **é**.
Results containing several Unicode code points arrive together in a
`Commit`. Escape or Backspace cancels an unfinished sequence. Clicking or
losing keyboard focus also cancels it.

Use `enable_raw_keyboard` to forward physical presses and releases. With
`enable_dual_keyboard`, each physical `Scan` can be followed by translated
`Stroke` events, one per resulting code point. This keeps Compose output
separate from input method commits. Repeats only produce `Stroke`.
Do not forward both events as input to the same application.

Call `modifiers(w)` while handling an input event to get its `SHIFT`, `CTRL`,
`ALT` and `SUPER` flags. For example, a Shift+click keeps its `SHIFT` flag
even when the key is released while Canvas waits for a presentation buffer.
Losing keyboard focus clears the flags and stops key repeat. On focus entry,
Canvas uses held Shift keys for Shift+Tab in the default `Key`/`Scan` mode
without replaying presses for keys already held.

## Checks

```sh
jihoop test --list
jihoop test damage wayland/dual wayland/damage wayland/scale_limit wayland/integer_scale
jihoop test render/regions render/scaled_clips render/scale_limit render/upload
```

The last command needs Vulkan. Optional `abi/layout` needs a C compiler and
Vulkan headers. `shaders` uses spirv-val. The library has no C build step.

[Apache License 2.0](LICENSE)
