# Transform

Full notes: [NODE_REGISTRY.md → Transform](https://github.com/Niik-l/Natron/blob/RB-2.6/NODE_REGISTRY.md#transform-2-nodes)

| Node | Status | What it does |
|---|---|---|
| **LensWarp** | Available | Undistort / Redistort using the same libmv PolynomialCameraIntrinsics lens model the CameraTracker solve optimizes — zero model mismatch by construction. … |
| **SphericalTransform** | Available | 8 projection types (equirect, cubemap, fisheye, etc.), rotation, interpolation. Faces format (cubemap mode): 6 per-face inputs in canonical order -Z, +Z, -X, +X, -Y, +Y enables split → edit → recombine HDRI workflows (each face is a separate image stream … |

_Status: **Available** = in the release builds; **Not in the build** = source exists but the node is not registered; **Retired** = replaced, kept so old projects load._
