# Bidi split-caret viewport evidence

For [VectorCraft PR #9924](https://github.com/storytold/vectorcraft/pull/9924), product head `2c0d0b9b`.

Before: upstream `0e410194` with the [#7094](https://github.com/storytold/vectorcraft/pull/7094) prerequisite at `5700b905`. After: the same fixture with the split-caret implementation. The four-character text is `aאבz`, using the exact Noto Sans Hebrew Regular font with no missing glyphs.

Both captures used the actual whole-app viewport, rendered offscreen on Windows with DX12's Microsoft Basic Render Driver (CPU), at 1000 × 700 and 100% zoom. All four PNGs were visually inspected. Capture assertions verified the original document remained unchanged.

- Before: one insertion caret at the opposing-run boundary.
- After on: the same solid primary position, a dim alternate position, and an RTL direction flag.
- After off: both carets and the flag disappear together.
- Keyboard: real egui Home, Shift+End and Home events select bytes 0–6 and collapse back to byte 0; the final image has the ordinary single caret.

Actual AccessKit trees accompany each image. Their focused node remains the Type multiline text input, including after keyboard navigation. The tree does not expose a separate alternate caret or full canvas-text selection; this evidence makes no screen-reader announcement claim. Input is offscreen egui events, not OS keyboard input. This is software-adapter evidence, not a hardware-GPU or reference-application comparison.

`evidence.json` contains image/tree hashes, focused-node excerpts and the actual keyboard-selection trace. The original raw trees are retained alongside the images.
