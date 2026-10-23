# Filter

Full notes: [NODE_REGISTRY.md → Filter](https://github.com/Niik-l/Natron/blob/RB-2.6/NODE_REGISTRY.md#filter-3-nodes)

| Node | Status | What it does |
|---|---|---|
| **PatchFill** | Available | Paint-out node. Fill Method Lattice (smooth ramp, below) or Stretch (2026-10-14: every fill pixel marches along Stretch Direction both ways until it leaves the grown shape, averages a Sample Band of clean pixels there and crossfades the two sides by distance … |
| **ContentFill** | Available | Content-aware fill, classical PatchMatch image completion (Barnes 2009, the pre-AI Photoshop method; no model). Inputs Source / Mask (hole) / Sample (optional mask of where patches may be borrowed from, the user's "grids"). … |
| **LensDefocus** | Available | Physically based depth of field from an image + depth pass (replaces the never-registered C++ ZDefocus; the community zDefocus PyPlug stays). … |

_Status: **Available** = in the release builds; **Not in the build** = source exists but the node is not registered; **Retired** = replaced, kept so old projects load._
