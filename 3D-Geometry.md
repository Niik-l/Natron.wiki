# 3D Geometry

Full notes: [NODE_REGISTRY.md → 3D Geometry](https://github.com/Niik-l/Natron/blob/RB-2.6/NODE_REGISTRY.md#3d-geometry-14-nodes)

| Node | Status | What it does |
|---|---|---|
| **Sphere3D** | Available | Tessellated sphere with equirectangular UVs. Uniform Scale knob (multiplies all axes on top of the per-axis Scale). Subdivision (Cycles) group (2026-10-13): Subdivide / Type / Dicing Rate / Max Level … |
| **Card3D** | Available | Flat textured quad. Image Aspect toggle (default on, Nuke parity): on, the card shape follows the img input's aspect ratio; off, it stays a unit square so a differently-shaped input doesn't resize it. … |
| **Cube3D** | Available | 24-vertex cube with per-face UVs. Uniform Scale knob (multiplies all axes on top of the per-axis Scale). Subdivision (Cycles) group (2026-10-13): Subdivide / Type / Dicing Rate / Max Level … |
| **Path3D** | Available | Camera rail (2026-09-16): a Catmull-Rom curve through control points placed and dragged in the 3D viewport (click a point of the selected node, move it with the gizmo; Add / Delete Point, Closed). … |
| **GeoBuilder** | Available | 2D grids drawn corner-to-corner in the viewer over the plate (Add Grid + 4 clicks; draggable corners; Rows/Columns), projected through the cam input onto a chosen plane (Ground XZ / Front XY / Side YZ / Facing camera, + Offset) on the frame they were drawn … |
| **MaskToGeo** | Available | Mask shapes -> 3D mesh (derived from the same idea as Nuke's ModelBuilder; companion of ReadMask, also takes any Roto / RotoPaint). … |
| **Zap3D** | Available | Procedural lightning bolt as 3D geometry (2026-10-09): the Nik Kit Zap bolt (midpoint displacement, branching, Wiggle, Restrike, Flicker, Progress, tip taper, Bolt Variation) between Start/End knobs or the from / to inputs (any node with Translate knobs … |
| **Cylinder3D** | Available | Tessellated cylinder with caps. Uniform Scale knob (multiplies all axes on top of the per-axis Scale). Subdivision (Cycles) group (2026-10-13): Subdivide / Type / Dicing Rate / Max Level, render-time adaptive dicing for true displacement (see Card3D). |
| **ReadGeo** | Available | Multi-format mesh loader: .glb/.gltf (glTF 2.0 via vendored cgltf, MIT), .fbx (binary + ASCII via vendored ufbx, MIT/public-domain … |
| **ReadGeoArchive** | Removed 2026-10-25 — hidden plugin-ID alias of ReadGeo  so old projects load; ReadGeo with Output Single Mesh OFF is the replacement. Historical description: | Scene-graph archive import for the scene formats (2026-10-14): .glb/.gltf (glTF 2.0, cgltf) and .fbx (ufbx) — the multi-emit counterpart of ReadGeo … |
| **ReadAlembicArchive** | Available | Multi-mesh Alembic archive loader — reads full scene hierarchies, builds per-entry world transforms from the archive chain. Supports animated xforms + animated deforming vertex meshes per entry. … |
| **ReadVDB** | Available | OpenVDB volume loader. PrincipledVolume fire rendering via Cycles (density/temperature/flame grids, absorption, remap curves); also a volume source for FastVolumeRender (real-time GPU preview) and ScanlineRender. Animated sequences with frame padding. … |
| **ReadSplats** | Available | 3D Gaussian splat (3DGS) scene loader. Formats: the binary .ply the standard trainers write (position, opacity, scale, rotation, spherical-harmonic colour), .splat (base colour only), .spz versions 1-3 (gzip; version 4 / zstd is refused with a message … |
| **SplatRender** | Available | GPU renderer for 3D Gaussian splat scenes (wgpu, SplatCore). Inputs: 0 = Scene (one to eight ReadSplats, directly or under a Scene3D / Group3D whose transform is applied; several are sorted and blended together), 1 = Camera (optional … |
| **Group3D** | Available | Groups up to 8 3D objects under one transform (Translate / Rotate / Scale / Uniform Scale, turning around Pivot X/Y/Z; Enable Transform off by default … |
| **Transform3D** | Available | Nuke TransformGeo (2026-10-19): the one-object form of Group3D (same class, getNumChildInputs() = 1, Enable Transform on by default). Inputs geo (any 3D node or a whole Group3D / Scene3D branch) + axis (optional parent transform, see Group3D). … |

_Status: **Available** = in the release builds; **Not in the build** = source exists but the node is not registered; **Retired** = replaced, kept so old projects load._
