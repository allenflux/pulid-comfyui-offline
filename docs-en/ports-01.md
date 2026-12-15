# PuLID · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply PuLID](#node-1) | `ApplyPulid` | 9 / 1 | `MODEL` |
| [Apply PuLID Advanced](#node-2) | `ApplyPulidAdvanced` | 11 / 1 | `MODEL` |
| [Load Eva Clip (PuLID)](#node-3) | `PulidEvaClipLoader` | 0 / 0 | `EVA_CLIP` |
| [Load InsightFace (PuLID)](#node-4) | `PulidInsightFaceLoader` | 1 / 0 | `FACEANALYSIS` |
| [Load PuLID Model](#node-5) | `PulidModelLoader` | 1 / 0 | `PULID` |

<a name="node-1"></a>

### Apply PuLID

Workflow ID `ApplyPulid` · Menu `pulid`

![Apply PuLID · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `pulid` | `PULID` | — |
| Required | `eva_clip` | `EVA_CLIP` | — |
| Required | `face_analysis` | `FACEANALYSIS` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `method` | `COMBO` | `fidelity` / `style` / `neutral` |
| Required | `weight` | `FLOAT` | -1.0 to 5.0 |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Optional | `attn_mask` | `MASK` | Mask |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### Apply PuLID Advanced

Workflow ID `ApplyPulidAdvanced` · Menu `pulid`

![Apply PuLID Advanced · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `pulid` | `PULID` | — |
| Required | `eva_clip` | `EVA_CLIP` | — |
| Required | `face_analysis` | `FACEANALYSIS` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1.0 to 5.0 |
| Required | `projection` | `COMBO` | Dropdown |
| Required | `fidelity` | `INT` | 0 to 32 |
| Required | `noise` | `FLOAT` | -1.0 to 1.0 |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Optional | `attn_mask` | `MASK` | Mask |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### Load Eva Clip (PuLID)

Workflow ID `PulidEvaClipLoader` · Menu `pulid`

![Load Eva Clip (PuLID) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `EVA_CLIP` | `EVA_CLIP` | — |

<a name="node-4"></a>

### Load InsightFace (PuLID)

Workflow ID `PulidInsightFaceLoader` · Menu `pulid`

![Load InsightFace (PuLID) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `provider` | `COMBO` | Dropdown |
| Output 1 | `FACEANALYSIS` | `FACEANALYSIS` | — |

<a name="node-5"></a>

### Load PuLID Model

Workflow ID `PulidModelLoader` · Menu `pulid`

![Load PuLID Model · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pulid_file` | `COMBO` | Dropdown |
| Output 1 | `PULID` | `PULID` | — |

[Node index](nodes.md)
