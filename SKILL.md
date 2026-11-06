---
name: live2d-cubism-vts
description: Turn a user-provided character illustration into a layered, rigged Live2D Cubism model and load it in VTube Studio. Use for end-to-end avatar work or for repairing gaps, misaligned parts, mouth shapes, and export failures along that path.
---

# Illustration → Cubism → VTube Studio

Deliver three distinct artifacts: an editable layered PSD, a saved Cubism `.cmo3` project, and a tested VTube Studio runtime package. Never call PSD import a completed rig, or a `.cmo3` a VTube Studio-ready export.

Follow [the detailed workflow](references/workflow.md) for layer design, Cubism binding, export, and VTS setup. Use the user's actual software version and UI labels; consult current [Live2D Editor manuals](https://docs.live2d.com/en/cubism-editor-manual/) and [VTube Studio model guide](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models) when the interface differs.

## Core decisions

1. Verify the user may use the illustration. Keep the source unchanged and create a separate working copy. Ask before uploading it to any external segmentation or image service unless the user already authorized that destination and image.
2. Inspect the image before choosing an automatic split. An automatic PSD is a starting point: audit each part against the original and redraw hidden surfaces. The original visible pose must line up before rigging.
3. Place parts according to physical occlusion. Face, scalp, neck, arm and leg underpaint must remain behind the visible edges they support. A layer's existence does not prove it is in the correct draw order.
4. Treat hair strands and accessories as shapes, not rectangular crops. Separate pieces along visible contours and extend the hidden root under the neighboring piece. For hinges, build overlap plus a clean underlayer; duplicated outlines at the overlap are defects.
5. Test closed mouth, half-open, full-open, blink, head turns, hair motion, shoulder/elbow movement, and knee movement at intended extremes. Check over a contrasting background at 200–400% zoom. Any white gap, doubled line, misplaced ear tip, or mouth interior showing through closed lips fails the gate. Fix and rerun the same pose.
6. Build the rig in Cubism: ArtMeshes, parent-child deformers, parameter keyforms, draw order, masks, and physics. Save `.cmo3`, build the texture atlas, then export runtime files. Confirm the exported package loads in VTube Studio and follows face and voice input.
7. Preserve the user's existing VTS settings when replacing a test model. Back up the old runtime folder and `.vtube.json` before overwriting. Report exactly which stages passed and which failed.

## Completion evidence

Provide links to the PSD, `.cmo3`, exported model folder, and small test sheet or clip. Verify that the PSD reopens with separate editable layers, the `.cmo3` reopens, the runtime folder contains the files VTS references, and VTS actually loads and animates. If any stage is unavailable, stop at that stage and state the remaining work plainly.
