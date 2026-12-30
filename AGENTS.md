# Working on Canvas

Check `git status` and preserve local edits. Read the [README](README.md)
and its [Korean edition](README.ko.md) before changing the public API.

- Keep Vulkan and Wayland independent. Canvas must work without fonts,
  image codecs, widgets or a compositor checkout.
- Describe the whole scene on every frame. Distinguish visible damage
  from the work needed to repair a buffer. Never reuse an unreleased slot.
- Keep borrowed images alive through presentation.

For buffer reuse, run `jihoop test --offline damage/history`.
Choose additional checks with `jihoop test --list`.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[frames and buffers](AGENTS-full.md#frames-and-buffers),
[input and checks](AGENTS-full.md#input-and-checks),
[shared tools](AGENTS-full.md#shared-tools)
or [tests and CI](AGENTS-full.md#tests-and-ci).
