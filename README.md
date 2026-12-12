<h1 align="center">Rizom Lab Rizomuv - UV Unwrapping and Island Packing Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Rizom Lab Rizomuv - UV unwrapping, island packing, texture layout, 3D UV editor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Rizom Lab Rizomuv on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open Install Guide</h2>

<p align="center">
  <a href="https://dsanchez5682.github.io/rizom-lab-rizomuv/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Rizom Lab Rizomuv

Rizom Lab Rizomuv is a dedicated UV editing application from Rizom Lab, used by 3D artists and texture painters to cut, unwrap, and pack UV shells into optimized texture layouts. It handles high-density meshes and works alongside common DCC and texturing pipelines.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 3.3 capable | Dedicated GPU with OpenGL 4.5 |
| Storage | 500 MB free space | 1 GB free space on SSD |
| Mesh handling | Single object up to ~500k triangles | Multi-object scenes over 1M triangles |

## Recipes

### Recipe N: Unwrap a hard-surface mesh with edge loops

Split a mechanical mesh into flat shells along sharp edges.

1. Import the mesh with File > Open and switch to the 3D view.
2. Select the model, then use Edge Mode to mark sharp seams with the Cut tool.
3. Open the Unwrap panel and click Unfold to relax the marked shells.
4. Press Pack to lay the shells into the 0-1 tile.

**Gotcha:** Unfold fails on non-manifold edges, so run a cleanup pass in your modeling app before importing.

### Recipe N: Pack islands into a fixed texture tile

Fit all UV shells into a specific 0-1 layout without overlap.

1. Select all shells in the UV view with Ctrl+A.
2. Open the Pack dialog and set the resolution to match your target texture.
3. Enable rotation and scaling options, then click Pack.
4. Review overlap with the Island overlap check.

**Gotcha:** Packing too tight can leave zero-pixel gaps that bleed under mipmapping, so leave a small margin.

### Recipe N: Match UV scale between two objects

Keep texel density consistent across props in the same scene.

1. Select both objects in the scene list.
2. Open the Transform panel and enable the texel density readout.
3. Set a target density value and apply it to the selected shells.
4. Repack both objects into a shared tile.
​
**Gotcha:** Density matching uses current shell scale, so unwrap and relax before you apply it.

### Recipe N: Export UVs to a modeling application

Send an unwrapped layout back to your DCC for texturing.

1. Finish packing and confirm no overlapping islands.
2. Open File > Export and choose the OBJ or FBX format.
3. Select the UV-only export option to keep the mesh unchanged.
4. Reload the file in your modeling app and verify the UV set.

**Gotcha:** Some formats write multiple UV sets, so confirm the correct set index on import.

### Recipe N: Straighten a UV shell for tiling textures
​
Align a shell to the axes so a repeating texture tiles cleanly.

1. Select the boundary loop of the shell in Edge Mode.
2. Use the Straighten tool to align the edge to U or V.
3. Relax the interior with the Optimize tool.
4. Check the result in the checker map view.

**Gotcha:** Straightening a shell with too few boundary edges distorts the interior, so add cuts first.
​
### Recipe N: Handle a dense scanned mesh

Unwrap a high-poly scan without freezing the viewport.

1. Isolate the mesh and hide unrelated objects.
2. Use auto-seam generation to create initial cuts.
3. Run Relax on selected regions instead of the whole mesh.
4. Pack only the visible shells, then unhide the rest.

**Gotcha:** Auto-seams on scans can produce many tiny islands, so merge close shells before packing.

## FAQ

### Can Rizomuv open OBJ and FBX files directly?

Yes, it imports both OBJ and FBX, and exports the same formats with UV data. Geometry is preserved unless you choose to modify it.

### Does Rizomuv work with multiple UV sets per object?
​
It supports multiple UV sets on a single mesh. You can switch between sets and pack each one independently.

### Can I run Rizomuv from a script instead of the interface?

Rizomuv ships with a Python scripting interface. Scripts can automate cutting, unwrapping, and packing inside batch jobs.

### What texture resolution should I target when packing?

Set the pack resolution to match your final texture map. Rizomuv packs into a normalized 0-1 tile, so the resolution only affects preview and output scale.

## Notes

Rizom Lab Rizomuv is a product of Rizom Lab. Windows, OBJ, and FBX are referenced for compatibility only. Feature names and menu paths may differ between releases, so check the version notes shipped with your build.

<!-- m:5a64a3f664 -->
