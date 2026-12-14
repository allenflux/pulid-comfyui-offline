<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="PuLID · 用参考人像约束生成角色的面部特征"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

从参考人像提取身份特征，再通过 PuLID 将这些特征注入生成模型。加载 PuLID、EVA-CLIP 与 InsightFace 后，可在高级入口调整身份约束的强度和作用阶段。

## 使用示例

![载入参考人像 → 提取身份特征 → 调整身份约束强度 → 采样对比人物特征](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.6**　·　**5** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install pulid-comfyui-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Apply PuLID**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply PuLID](docs-cn/ports-01.md#node-1) | `ApplyPulid` | 9 / 1 | `MODEL` |
| [Apply PuLID Advanced](docs-cn/ports-01.md#node-2) | `ApplyPulidAdvanced` | 11 / 1 | `MODEL` |
| [Load Eva Clip (PuLID)](docs-cn/ports-01.md#node-3) | `PulidEvaClipLoader` | 0 / 0 | `EVA_CLIP` |
| [Load InsightFace (PuLID)](docs-cn/ports-01.md#node-4) | `PulidInsightFaceLoader` | 1 / 0 | `FACEANALYSIS` |
| [Load PuLID Model](docs-cn/ports-01.md#node-5) | `PulidModelLoader` | 1 / 0 | `PULID` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# pulid-comfyui-offline

Offline-ready, memory-guarded repackaging of [PuLID_ComfyUI](https://github.com/cubiq/PuLID_ComfyUI) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `4` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
