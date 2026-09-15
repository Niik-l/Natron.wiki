# Matchmove

Full notes: [NODE_REGISTRY.md → Matchmove](https://github.com/Niik-l/Natron/blob/RB-2.6/NODE_REGISTRY.md#matchmove-3d-reconstruction-2-nodes)

| Node | Status | What it does |
|---|---|---|
| **CameraTracker** | Available | 3D camera solve from 2D feature tracks (libmv simple_pipeline). Track: multi-scale Harris detect (Feature Scale Normal/Large/Both, bucketed for even coverage; Detection Sensitivity 0–100 … |
| **PointCloudGenerator** | Available | Dense point cloud from footage (input 0 = Source) + a solved camera (input 1 = Camera, any CameraProvider). Pre-renders the range to a grayscale cache … |

_Status: **Available** = in the release builds; **Not in the build** = source exists but the node is not registered; **Retired** = replaced, kept so old projects load._
