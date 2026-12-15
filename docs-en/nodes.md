# PuLID · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### pulid

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply PuLID](ports-01.md#node-1) | `ApplyPulid` | 9 / 1 | `MODEL` |
| [Apply PuLID Advanced](ports-01.md#node-2) | `ApplyPulidAdvanced` | 11 / 1 | `MODEL` |
| [Load Eva Clip (PuLID)](ports-01.md#node-3) | `PulidEvaClipLoader` | 0 / 0 | `EVA_CLIP` |
| [Load InsightFace (PuLID)](ports-01.md#node-4) | `PulidInsightFaceLoader` | 1 / 0 | `FACEANALYSIS` |
| [Load PuLID Model](ports-01.md#node-5) | `PulidModelLoader` | 1 / 0 | `PULID` |
