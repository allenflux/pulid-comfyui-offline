# PuLID · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply PuLID](#node-1) | `ApplyPulid` | 9 / 1 | `MODEL` |
| [Apply PuLID Advanced](#node-2) | `ApplyPulidAdvanced` | 11 / 1 | `MODEL` |
| [Load Eva Clip (PuLID)](#node-3) | `PulidEvaClipLoader` | 0 / 0 | `EVA_CLIP` |
| [Load InsightFace (PuLID)](#node-4) | `PulidInsightFaceLoader` | 1 / 0 | `FACEANALYSIS` |
| [Load PuLID Model](#node-5) | `PulidModelLoader` | 1 / 0 | `PULID` |

<a name="node-1"></a>

### Apply PuLID

工作流标识 `ApplyPulid`　·　菜单 `pulid`

![Apply PuLID · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `pulid` | `PULID` | — |
| 必填 | `eva_clip` | `EVA_CLIP` | — |
| 必填 | `face_analysis` | `FACEANALYSIS` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `method` | `COMBO` | `fidelity` / `style` / `neutral` |
| 必填 | `weight` | `FLOAT` | -1.0 ～ 5.0 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### Apply PuLID Advanced

工作流标识 `ApplyPulidAdvanced`　·　菜单 `pulid`

![Apply PuLID Advanced · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `pulid` | `PULID` | — |
| 必填 | `eva_clip` | `EVA_CLIP` | — |
| 必填 | `face_analysis` | `FACEANALYSIS` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight` | `FLOAT` | -1.0 ～ 5.0 |
| 必填 | `projection` | `COMBO` | 下拉选项 |
| 必填 | `fidelity` | `INT` | 0 ～ 32 |
| 必填 | `noise` | `FLOAT` | -1.0 ～ 1.0 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### Load Eva Clip (PuLID)

工作流标识 `PulidEvaClipLoader`　·　菜单 `pulid`

![Load Eva Clip (PuLID) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `EVA_CLIP` | `EVA_CLIP` | — |

<a name="node-4"></a>

### Load InsightFace (PuLID)

工作流标识 `PulidInsightFaceLoader`　·　菜单 `pulid`

![Load InsightFace (PuLID) · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 输出 1 | `FACEANALYSIS` | `FACEANALYSIS` | — |

<a name="node-5"></a>

### Load PuLID Model

工作流标识 `PulidModelLoader`　·　菜单 `pulid`

![Load PuLID Model · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pulid_file` | `COMBO` | 下拉选项 |
| 输出 1 | `PULID` | `PULID` | — |

[返回节点索引](../README.md#catalog)
