# Filter

Full notes: [NODE_REGISTRY.md → Filter](https://github.com/Niik-l/Natron/blob/RB-2.6/NODE_REGISTRY.md#filter-3-nodes)

| Node | Status | What it does |
|---|---|---|
| **PatchFill** | Available | Paint-out node. Fill Method Lattice (smooth ramp, below) or Stretch (2026-10-14: every fill pixel marches along Stretch Direction both ways until it leaves the grown shape, averages a Sample Band of clean pixels there and crossfades the two sides by distance … |
| **VectorGenerator** | Available | Motion vectors from footage by optical flow (shared engine Engine/Dev/PostFX/FlowCore, a Dense-Inverse-Search style estimator: image pyramid, overlapping patches located by inverse-compositional Lucas-Kanade from the coarser level, blended to a dense field … |
| **TimeFlow** | Available | Optical-flow retime (slow motion, speed-ups, ramps) on the shared engine Engine/Dev/PostFX/FlowCore. In-between frames are built by looking each pixel up in the two nearest source frames along the forward and the backward motion field and mixing by closeness i … |
| **ContentFill** | Available | Content-aware fill, classical PatchMatch image completion (Barnes 2009, the pre-AI Photoshop method; no model). Inputs Source / Mask (hole) / Sample (optional mask of where patches may be borrowed from, the user's "grids"). … |
| **LensDefocus** | Available | Physically based depth of field from an image + depth pass (replaces the never-registered C++ ZDefocus; the community zDefocus PyPlug stays). … |

_Status: **Available** = in the release builds; **Not in the build** = source exists but the node is not registered; **Retired** = replaced, kept so old projects load._
