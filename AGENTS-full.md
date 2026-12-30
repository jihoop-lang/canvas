# Canvas development guide

## Frames and buffers

Keep the [drawing API](mod.jhp), [Vulkan renderer](vulkan/mod.jhp) and
[Wayland client](wayland/mod.jhp) usable at their respective boundaries.
The client owns the socket and both presentation slots. Wait for release
before painting into either slot. Close exported descriptors and keep
sampled buffers alive until drawing has finished.

- Start with a complete picture. Balance clips before presentation.
  Damage describes what may differ, including the old and new bounds.
  Omitting damage requests a full repaint. A zero-sized box declares
  no change. Round outwards when converting logical to device pixels.
- Track missed updates per slot. Repair conservatively on a new slot,
  scale or format change, resize or failed submission. Only advertise
  visible changes to the compositor. Check the two regions separately.
- Upload regions in source pixels before using a texture in a frame.
  Readback borrows premultiplied BGRA8 data. Copy it before the next
  frame, resize or close. Publish a [snapshot](snapshot.jhp) only after
  a successful write and close. See [presentation](README.md#drawing-and-presentation).

## Input and checks

Distinguish physical `Scan` events, translated `Stroke` events and IME
commits. Avoid delivering a physical and translated event twice to one
application. Retain event-time modifiers. Losing focus clears modifiers
and repeat state. Keep one pending paste per window and respect the byte
count of the borrowed reply.

| Change | Cases and requirements |
| --- | --- |
| Geometry and slot reuse | `damage/scale`, `damage/history`, `damage/partition` or the `damage` group |
| Wayland input and presentation | `wayland/dual`, `wayland/text`, `wayland/clipboard`, `wayland/damage` |
| GPU pixels and transfers | `render/regions`, `render/upload`, `render/alpha` with a Vulkan driver |
| Capture and saved pixels | `snapshots/pixels`, `snapshots/tiles` with Vulkan |
| Native layout and shaders | `abi/layout` needs a C compiler and Vulkan headers. The `shaders` group uses `spirv-val`. |

Run `jihoop test --offline render/regions render/upload` for a texture change.
Keep the library build independent of the optional native and shader tools.

## Shared tools

Look for problems in dependencies even when only this project shows them.
When you copy a helper, rely on a private API, pack typed values into an
integer or rebuild arguments as text, reduce the problem to a small example.
Check the public API, the revision in use and other callers. Prefer an
existing operation and improve its examples if it was hard to find.

Keep typography and widgets in gui and server policy in the compositor.
Check the actual canvas pin with `jihoop path canvas` in the consumer
manifest directory. Select `headless/shm` in gui or `vulkan/scene` in jway
against that commit for a shared presentation change.

Fix shared behavior in the component that owns it. Use the smallest useful
change here and test both the owner and the original workflow, including
boundaries and failures. Remove obsolete workarounds. If an upstream fix
is out of scope or its source is unavailable, report the reproducer, impact,
paths, proposed fix and when any remaining workaround can go.

## Tests and CI

Keep the entry, dependencies and resources in [project.jhp](project.jhp),
targets in [build.jhp](build.jhp) and repeatable jobs in [ci.jhp](ci.jhp).
Write scripts and helpers in Jihoop. Use `std.task` with separate arguments.
Register one file per topic with `pub import` in `tests/main.jhp` or use
`tests/optional.jhp` for groups that need extra tools. Use `std.testing` and
put shared helpers under `testing/`. Do not add private runners.

Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `jihoop test --groups`, `jihoop test --list`
and `jihoop test --show GROUP/CASE` to choose cases. Run each new case by
ID and its group when relevant. Check affected script modes and arguments.
Write guides, default docs and examples in English. Put Korean translations
in `*.ko.md` or `docs/ko/`. Test behavior independently of each edition's
examples. Check changed links, examples and workflow commands.

In each checkout, read the README and local instructions, check Git status
and preserve local work. Reuse valid caches. Leave full suites,
installation sweeps and unrelated optional checks to CI unless requested
or needed to reproduce a failure. Push commits or tags only when authorized.
Report the commit or tag, local results and an Actions link. Leave CI,
deployments and releases running unless asked to monitor them.
