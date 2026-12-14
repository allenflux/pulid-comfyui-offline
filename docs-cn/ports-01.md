# PuLID\_ComfyUI · 接线图册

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

```mermaid
flowchart LR
    N["Apply PuLID"]
    A["model · MODEL<br/>pulid · PULID<br/>eva_clip · EVA_CLIP<br/>face_analysis · FACEANALYSIS<br/>另有 5 项"] -->|必填| N
    B["attn_mask · MASK"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Apply PuLID Advanced"]
    A["model · MODEL<br/>pulid · PULID<br/>eva_clip · EVA_CLIP<br/>face_analysis · FACEANALYSIS<br/>另有 7 项"] -->|必填| N
    B["attn_mask · MASK"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Load Eva Clip (PuLID)"]
    N -->|输出| Z["EVA_CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `EVA_CLIP` | `EVA_CLIP` | — |

<a name="node-4"></a>

### Load InsightFace (PuLID)

工作流标识 `PulidInsightFaceLoader`　·　菜单 `pulid`

```mermaid
flowchart LR
    N["Load InsightFace (PuLID)"]
    A["provider · COMBO"] -->|必填| N
    N -->|输出| Z["FACEANALYSIS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 输出 1 | `FACEANALYSIS` | `FACEANALYSIS` | — |

<a name="node-5"></a>

### Load PuLID Model

工作流标识 `PulidModelLoader`　·　菜单 `pulid`

```mermaid
flowchart LR
    N["Load PuLID Model"]
    A["pulid_file · COMBO"] -->|必填| N
    N -->|输出| Z["PULID"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pulid_file` | `COMBO` | 下拉选项 |
| 输出 1 | `PULID` | `PULID` | — |

[返回节点索引](../README.md#catalog)
