# 3D Printing

A personal workspace for 3D printing, 3D modelling, and experiments involving the extraction and preparation of digital assets for physical printing.

The original repository was created with only a short note — `STL Fusion Creality`. The exact initial scope is not fully documented. The description below reconstructs the likely direction from later recollections and should be treated as a working concept, not a confirmed record of every original intention.

## Main Direction

Explore workflows for turning digital 3D assets into printable physical objects, using tools such as Blender and 3D printing software.

One remembered experiment involved trying to extract a playable character (avatar) from a video game in order to create a physical figurine. The character model was not successfully recovered. During the attempt, various game environment textures and assets — including textures of walls, trees, and other scenery — were extracted instead.

This suggests a possible focus on **game asset extraction and conversion for 3D printing**, while keeping the broader 3D modelling and printing scope open.

## Potential Workflow

A possible end-to-end workflow for this type of project:

1. **Find the source asset** — identify the game, application, or other source containing the desired object.
2. **Inspect available resources** — determine whether the source contains model geometry, textures, materials, skeletons, or other relevant data.
3. **Extract the asset** — use suitable tools for the specific game or file format, where extraction is technically and legally permitted.
4. **Reconstruct and prepare** — import usable geometry into Blender or another 3D editor; repair missing geometry, materials, and mesh issues.
5. **Make the model printable** — check scale, mesh integrity, wall thickness, disconnected parts, overhangs, and other printability requirements.
6. **Export** — prepare an STL or another format supported by the chosen slicer.
7. **Slice and print** — configure the print in the appropriate slicer and test the physical result.

This is a conceptual workflow. No particular extraction tool, game, or completed character model is currently documented.

## Possible Areas of Work

### Game Assets
- Investigate extraction of character and environment models from games.
- Understand differences between textures, meshes, materials, and rigged character models.
- Explore whether extracted models can be converted into standalone printable geometry.
- Preserve notes about unsuccessful extraction attempts and format-specific limitations.

### Blender and 3D Modelling
- Inspect and clean imported meshes.
- Separate or combine model parts.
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

- **Blender** — 3D modelling and mesh preparation.
- **STL** — a target format for printable geometry.
- **Fusion** — mentioned in the original repository note; the exact intended role or product is not yet confirmed.
- **Creality** — associated with the 3D printing hardware/workflow.

Specific software versions, game extraction tools, file formats, and hardware configurations should be added only when confirmed.

## Current Status

- [x] Repository created.
- [x] Initial idea and remembered experiment documented.
- [ ] Identify the game involved in the original extraction attempt.
- [ ] Recover the tools or methods used to extract the game resources.
- [ ] Determine whether any original extracted files or Blender projects still exist.
- [ ] Test a complete workflow using a legally usable source model.
- [ ] Produce and document a successful printable model.

## Notes and Uncertainties

- The original goal of extracting a game character for printing is based on recollection, not on files currently stored in this repository.
- The extraction attempt appears to have yielded environment textures, but it is not yet clear whether any 3D geometry was recovered.
- The original mention of Fusion is too brief to establish whether it referred to Autodesk Fusion or another tool.
- This repository may eventually cover general 3D modelling and printing projects beyond game asset extraction.

## Repository Principle

Keep source assets, extracted files, Blender projects, exported meshes, slicer profiles, and print results organized where practical. Record the source and conversion steps so that successful results can be reproduced.

Do not treat an extracted texture as a 3D model: textures and geometry are different asset types and require different workflows.
