---
name: xxd-panel-428
description: "XXD Panel 428｜Two-Colour Seal: keeps the photograph and turns its subject into a commemorative square stamp on a warm off-white ground, with large geometric shapes layered diagonally out of step inside the stamp face. Relief-cut single lines, hard-edge flat colour, stipple and horizontal rules share one block with the lettering, stamped with dry-brush gaps and pooled ink. A cool hue and a warm hue from the photo lock as vivid mid-high-key spot colours, cool for lettering and rules, warm for the subject. The stamp sits centred and slightly high, with a left-aligned exhibit label below: a heavy small title, a place at the right and a short description, plus English romanisation inside the stamp. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-428 or asks for a two-colour seal, stippled souvenir stamp or exhibit-label poster from a photo."
---

# XXD Panel 428

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

Above, the photograph stays as it was taken, with no added words, and below it the subject becomes a commemorative stamp on a warm off-white ground. Large geometric shapes are layered diagonally out of step and gathered inside a square stamp face that sits on the centre axis, slightly high. Relief-cut single lines, hard-edge flat colour, stippled fills and bands of horizontal parallel rules are cut with the lettering into one block and stamped with dry-brush gaps and pooled ink. One cool hue and one warm hue come from the photograph and lock as vivid mid-high-key spot colours that change with the photo: cool for the lettering and the rules, warm for the subject, in strong warm-cool contrast and a bright, nostalgic souvenir feeling. Image and lettering together roughly equal the empty ground below; margins stay wide, nothing touches an edge, and empty areas stay bare. Inside the stamp the title sits beside a line of English romanisation, both cut into the same block. Below it a left-aligned exhibit label gives a small heavy title, a place name at the right end, and one line of description. The title names a specific object, action or place from the photograph, not a reflection. Text may be in any language, and Chinese, when used, is in simplified characters. Reject a photographic lower half, gradients, a third colour, swapped warm and cool roles, decoration in the empty ground, anything touching the edge, a sentimental title, traditional Chinese characters, and a stamp without English romanisation beside the title.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-428/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-428-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
