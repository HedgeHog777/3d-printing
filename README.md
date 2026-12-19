# 3D Printing

A personal workspace for 3D printing, 3D modelling, and experiments involving the extraction and preparation of digital assets for physical printing.

## Main Direction

One of the original experiments was to extract **Tav, the player character from Baldur's Gate 3**, with the goal of turning the character into a physical figurine.

The experiment used **Ninja Ripper with the game running through DirectX 11**. A scene at the in-game camp was captured and the resulting assets were imported into Blender.

The capture was not a clean export of Tav as one complete character. It produced a large, chaotic collection of scene and background meshes mixed with character components from multiple characters present at the camp. The recovered character-related pieces included modular body and equipment parts such as:

- Torso, legs, arms, hands, and feet
- Head, hair, and beard
- Eyes and teeth
- Armour pieces and weapons

At the time, the pieces had not yet been reliably separated and identified as belonging to Tav rather than other camp characters. The central challenge was therefore not just extracting assets, but sorting the captured geometry and reconstructing the intended character from a mixed scene capture.

## Baldur's Gate 3 Extraction Experiment

### Capture and Import

1. Run Baldur's Gate 3 using DirectX 11.
2. Use Ninja Ripper to capture the camp scene.
3. Import the captured resources into Blender.
4. Inspect the resulting collection of environment geometry and character components.

### Sorting the Captured Meshes

The imported scene contained many unrelated objects, making manual inspection difficult.

A Blender script was used to arrange selected meshes in a grid based on their bounding-box volume. The arrangement preserved each object's original scale and rotation, making it easier to visually inspect the pieces without changing their transforms.

Large objects could be hidden from the inspection view to reduce clutter. The purpose was to turn the raw capture into something that could be examined systematically and to identify the character parts among the scene dump.

### Intended Result

The intended result was to identify and assemble Tav's character geometry, prepare it in Blender, and eventually create a printable figurine.

The capture contained useful character components, but the available notes do not establish that a complete Tav model was successfully reconstructed or exported as a print-ready model.

## Potential Workflow

A possible end-to-end workflow for this type of project:

1. **Capture or extract the source asset** — use a suitable method for the specific game and rendering API.
2. **Import and inspect** — bring the captured geometry into Blender and identify scene, environment, and character assets.
3. **Sort and isolate** — organize meshes, compare their shapes, and identify the components belonging to the desired character.
4. **Reconstruct** — assemble the relevant parts and address missing geometry, materials, and mesh issues.
5. **Make the model printable** — check scale, mesh integrity, wall thickness, disconnected parts, overhangs, and other printability requirements.
6. **Export** — prepare an STL or another format supported by the chosen slicer.
7. **Slice and print** — configure the print and test the physical result.

This describes the intended direction, not a claim that every stage was completed.

## Possible Areas of Work

### Game Assets
- Investigate extraction of character and environment models from games.
- Understand differences between textures, meshes, materials, and rigged character models.
- Separate character components from large scene captures.
- Explore whether extracted models can be converted into standalone printable geometry.
- Preserve notes about unsuccessful extraction attempts and format-specific limitations.

### Blender and 3D Modelling
- Inspect and sort imported meshes.
- Separate or combine model parts.
- Reconstruct characters from modular components.
- Repair geometry and prepare watertight meshes.
- Adjust scale and details for physical printing.
- Create or modify models where direct extraction is not possible.

### 3D Printing
- Prepare models for FDM printing.
- Consider supports, orientation, tolerances, wall thickness, and material limitations.
- Keep slicer settings and successful print notes alongside relevant models.
- Record the printer and software used for each experiment.

## Tools and Formats

Known or tentatively associated with this workspace:

- **Ninja Ripper** — used for the Baldur's Gate 3 capture through DirectX 11.
- **Blender** — used to import and inspect the captured geometry, and to organize meshes.
- **STL** — a target format for printable geometry.
- **Fusion** — mentioned in the original repository note; the exact intended role or product is not yet confirmed.
- **Creality** — associated with the 3D printing hardware/workflow.

Specific software versions, other extraction tools, file formats, and hardware configurations should be added only when confirmed.

## Current Status

- [x] Repository created.
- [x] Original Baldur's Gate 3 / Tav extraction experiment documented.
- [x] Ninja Ripper and DirectX 11 capture method identified.
- [x] Blender import and mesh-sorting experiment documented.
- [ ] Locate the original Ninja Ripper capture files and Blender project, if they still exist.
- [ ] Reliably identify and isolate Tav's components from the mixed camp capture.
- [ ] Reconstruct a complete character model.
- [ ] Prepare and export a printable model.
- [ ] Document a successful physical print.

## Notes and Uncertainties

- The target character was Tav from Baldur's Gate 3.
- The capture was made at the camp, where multiple characters were present; this resulted in mixed character components and scene geometry.
- The recovered parts included body parts, facial components, armour, and weapons, but the old notes do not establish a completed, reliably identified Tav assembly.
- The original mention of Fusion is too brief to establish whether it referred to Autodesk Fusion or another tool.
- This repository may eventually cover general 3D modelling and printing projects beyond game asset extraction.

## Repository Principle

Keep source assets, extracted files, Blender projects, exported meshes, slicer profiles, and print results organized where practical. Record the source and conversion steps so that successful results can be reproduced.

Do not treat an extracted texture as a 3D model: textures and geometry are different asset types and require different workflows.
