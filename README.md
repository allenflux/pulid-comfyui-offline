# PuLID

简体中文 · [English](README.en.md)

## 简介

从参考人像提取身份特征，再通过 PuLID 将这些特征注入生成模型。

**主要功能**

- 结合 EVA-CLIP 与 InsightFace 提取参考人脸特征
- 用 `weight` 和起止进度控制身份特征的影响强度与时段
- 通过 `attn_mask` 限制身份引导的作用区域

<details>
<summary>常用参数的可选值</summary>

- [Load InsightFace (PuLID)](docs-cn/ports-01.md#node-4) · `provider`  
  `CPU` · `CUDA` · `ROCM` · `CoreML`

</details>

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>调整参考人像对生成结果的影响</summary>

相关节点　[Load PuLID Model](docs-cn/ports-01.md#node-5) · [Load Eva Clip (PuLID)](docs-cn/ports-01.md#node-3) · [Load InsightFace (PuLID)](docs-cn/ports-01.md#node-4) · [Apply PuLID Advanced](docs-cn/ports-01.md#node-2)

![调整参考人像对生成结果的影响](docs-cn/art/workflow.svg)

![Load PuLID Model 接线图](docs-cn/art/node-005.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Load PuLID Model](docs-cn/ports-01.md#node-5)。

从参考人像提取身份特征，将特征接入生成模型。固定提示词和随机种子，分别调整约束强度与生效区间，比较面部特征和画面风格的变化。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install pulid-comfyui-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Apply PuLID Advanced`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
