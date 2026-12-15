# PuLID

[简体中文](README.md) · English

## About

Guide image generation with identity features from a reference portrait. Adjust the strength and timing of PuLID conditioning during sampling.

**Features**

- Facial features from EVA-CLIP and InsightFace
- Adjustable identity strength and sampling interval
- Regional identity guidance with `attn_mask`

<details>
<summary>Supported options for common parameters</summary>

- [Load InsightFace (PuLID)](docs-en/ports-01.md#node-4) · `provider`  
  `CPU` · `CUDA` · `ROCM` · `CoreML`

</details>

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Tune the influence of a reference portrait</summary>

Nodes · [Load PuLID Model](docs-en/ports-01.md#node-5) · [Load Eva Clip (PuLID)](docs-en/ports-01.md#node-3) · [Load InsightFace (PuLID)](docs-en/ports-01.md#node-4) · [Apply PuLID Advanced](docs-en/ports-01.md#node-2)

![Tune the influence of a reference portrait (Chinese diagram)](docs-cn/art/workflow.svg)

![Load PuLID Model wiring diagram](docs-cn/art/node-005.svg)

</details>

## ComfyUI workflow

Start with [Load PuLID Model](docs-en/ports-01.md#node-5).

1. Load the reference portrait.
2. Extract identity features.
3. Tune the identity weight.
4. Sample and compare facial features.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install pulid-comfyui-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Apply PuLID Advanced`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
