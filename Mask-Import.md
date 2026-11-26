# Mask Import

Full notes: [NODE_REGISTRY.md → Mask Import](https://github.com/Niik-l/Natron/blob/RB-2.6/NODE_REGISTRY.md#mask-import-2-nodes)

| Node | Status | What it does |
|---|---|---|
| **ReadMask** | Available | Vector-file importer that IS a Roto node (derived from vectorNuke, GPL-2.0). SVG v1: full path grammar (M/L/H/V/C/S/Q/T/A/Z with implicit repeats), rect/circle/ellipse/line/polyline/polygon, nested transform chains, viewBox mapping, cascading styles … |
| **TraceMask** | Available | Bitmap tracing → shapes — NOT a roto node (no RotoContext, no overlay/serialization): auto-traces the source image on input/parameter change (current frame) with an in-house binary border tracer (connected components + Moore boundary tracing … |

_Status: **Available** = in the release builds; **Not in the build** = source exists but the node is not registered; **Retired** = replaced, kept so old projects load._
