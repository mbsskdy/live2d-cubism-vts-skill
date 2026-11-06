# Full workflow

## 1. Prepare and plan the split

- Save the original illustration unchanged; record its size and background. Work at a consistent canvas size and color space. Keep a flattened reference layer outside the deliverable art hierarchy.
- Make a layer map before cutting. For a talking avatar, at minimum: back hair/scalp, face without eyes and mouth marks, neck, left/right brows, eye whites, irises/pupils, upper lids/lashes, lower lids, nose, closed mouth, open mouth cavity, tongue/teeth/lip edges, bangs by strand, side hair, headband/ears/accessories, torso/clothing, upper arms, forearms, hands, thighs, calves, and feet/shoes. Split clothing or ornaments further when they must move independently.
- Use automatic segmentation only to obtain candidate masks. Compare the PSD composite with the source. Identify missing cat ears, shoes, roots, shadows, scalp, inner mouth, and any background baked into a layer.
- Paint hidden continuations: scalp behind bangs/headband, face beneath movable eyes and mouth, neck inside the head and collar, upper arm inside the sleeve, forearm inside the cuff, thigh inside the skirt, calf beneath the knee and sock, shoe beneath trouser/legwear. Extend enough for the *planned* movement range; there is no universal pixel margin.
- Keep outlines only on the visible edge. At a joint, the moving foreground segment may overlap the underpaint, but the underpaint must not expose a second outline when it moves.
- Mouth: a neutral closed lip line and an open interior must be distinct. Do not merely scale the closed mouth. Make at least closed, medium, and open previews with cavity, tongue, and lip/teeth visibility coordinated. The open-mouth fill should have no rectangular halo or face-color patch.
- Export a PSD with meaningful names and correct back-to-front order. Reload it in a PSD reader and compare its composite with the source at 100%, then inspect detail crops at 200–400%.

## 2. Pose tests before Cubism

- Assemble the individual layers into a neutral image. Simulate small and extreme relative movement of head, bangs, ears, shoulders, elbows, knees, and feet; also inspect the opposite direction. Use a colored background so transparent holes are obvious.
- A simple rigid rotation is a stress test, not proof of final Cubism deformation. Fix missing underpaint or draw order in the source PSD. If the rigid test reveals only distortion that the intended mesh deformation avoids, document and verify that exact pose in Cubism.
- Do not pass a defect merely because it is small at full-body scale. Zoom in on headband/ear roots, forehead, eyelids, mouth, neck, sleeves, wrists, knees, and shoes. In this project, triangular cat-ear roots, forehead gaps, and shoe/legwear joins were known failure points.

## 3. Import and rig in Cubism Editor

- In the Modeling workspace, File → Open the PSD or drag it into the canvas. Choose **create a new model** unless the user explicitly wants a PSD reimport into an existing model. Choose display resolution separately from the actual art resolution. Save a new `.cmo3` before changing the rig. See [Live2D PSD import](https://docs.live2d.com/en/cubism-editor-manual/psd-import/).
- Confirm every imported ArtMesh and its visibility/draw order. Generate and refine meshes around irregular edges. Build a parent hierarchy: body → neck/head → face features, with separate child deformers for bangs, side hair, ears, tail, arms, hands, and legs. Use warp deformers for shaping and rotation deformers for rigid pivots. The hierarchy should move child features with the parent; independent hair sway is added beneath the head parent. See [deformers](https://docs.live2d.com/en/cubism-editor-manual/deformer/) and [parent-child setup](https://docs.live2d.com/en/cubism-editor-manual/setting-of-parent-child-relation/).
- Create parameter keyforms and edit every endpoint, returning to neutral to inspect interpolation. Typical VTS-facing IDs include `ParamAngleX`, `ParamAngleY`, `ParamAngleZ`, `ParamBodyAngleX`, `ParamEyeLOpen`, `ParamEyeROpen`, `ParamEyeBallX`, `ParamEyeBallY`, `ParamMouthOpenY`, and `ParamMouthForm`; confirm current Cubism/VTS conventions in the target version. Add brows, breathing, hair, ears, arms, and legs only when their geometry is actually bound. See [parameter keyforms](https://docs.live2d.com/en/cubism-editor-manual/edit-parameters/).
- For closed eyes, deform or swap the eyelid/lash shapes without leaving an iris visible. For speech, coordinate closed lip opacity/deformation with mouth cavity, tongue, teeth, and open lip edges across the full `ParamMouthOpenY` range. Test lip corners at neutral and head-turn extremes.
- Set up physics for hair/ears/accessories after the base keyforms work. Drive physics outputs to dedicated parameters rather than confusing them with face tracking parameters. See [physics settings](https://docs.live2d.com/en/cubism-editor-manual/physical-operation-setting/).
- Save and reopen `.cmo3`. Sweep all parameters and inspect the high-risk joins on a nonwhite background. Reimporting a revised PSD can change meshes/keyforms, so back up the project and recheck bound parts after reimport.

## 4. Export the runtime model

- Build/check the texture atlas, then File → Export for Runtime/Embedded File → Export as MOC3, according to the installed Cubism version. Export physics with the model so the model index registers it; include expressions and motions if used. See [Live2D runtime export](https://docs.live2d.com/en/cubism-editor-manual/export-moc3-motion3-files/) and [texture atlas](https://docs.live2d.com/en/cubism-editor-manual/texture-atlas-edit/).
- Inspect the package: `.model3.json` must reference an existing `.moc3`, textures, and physics file if physics is used. Verify JSON paths relative to the model folder. A `.cmo3` alone cannot be imported into VTube Studio.

## 5. Load and test in VTube Studio

- Put the complete runtime folder inside VTube Studio's `StreamingAssets/Live2DModels` directory. Use VTS's **Import your own Model → Open folder** to find the correct location. Reload/restart VTS if it does not detect the folder. See [VTube Studio import](https://github.com/DenchiSoft/VTubeStudio/wiki/Getting-Started) and [model files](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models).
- Select the model and map camera inputs to face/head/eye parameters. Check microphone mouth input separately. Run auto-setup only after the parameter IDs and ranges are correct. Keep the default tracking sensitivities initially; tune only observed problems.
- Test live: eyes open/closed independently, looking around, head X/Y/Z, speech at soft/normal/loud volume, hair and ear follow, arms and legs at their implemented poses. Inspect for missing textures, flipped draw order, detached hair, blank joints, and mouth cavity leaks. Save VTS configuration only after these pass.
- When replacing a prior test version, preserve its `.vtube.json`, hotkeys, and calibration. Replace only the intended model folder after a backup and reload. Do not remove or overwrite unrelated models.

## Report

Use a short stage table: PSD verified, Cubism rig verified, runtime export verified, VTS live test verified. Mark each `passed`, `failed`, or `not yet done`, and attach the artifact or screenshot that demonstrates the claim. Never infer live tracking from a static PNG or PSD preview.
