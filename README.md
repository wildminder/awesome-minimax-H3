# Awesome MiniMax-H3

A curated list of models, text encoders, quants, and tools for the MiniMax-H3 omni-modal video generation model.

<div align="center">

<img src="https://github.com/user-attachments/assets/0c373d38-4c80-4140-b17e-4cfc6aa281c7" />

[![Telegram][telegram-shield]][telegram-url]
[![X][x-shield]][x-url]

</div>

<details>
<summary><b>Table of Contents</b></summary>

* [Models](#models)
  * [Checkpoints](#checkpoints)
  * [Quantized Models](#quants)
    * [GGUF](#gguf)
    * [Fine-tuned Checkpoints](#finetunes)
* [Text Encoders](#text-encoder)
  * [Alternative Encoders](#enc-alt)
  * [Qwen3.5-9B Encoder](#enc-qwen35)
  * [TE-PK Encoders](#enc-tepk)
* [Separated Components](#components)
  * [VAE (Video & Audio)](#components-vae)
  * [Tiny Autoencoder (TAE)](#tae)
  * [Image VAE (Mamad8)](#cliproj)
  * [Clip Projection (ClipProj)](#cliproj)
  * [Mixed-Resolution Maps](#mpeg)
  * [Temporal Latent Upscaler](#tupscaler)
* [LoRA](#lora)
  * [All LoRAs](#lora)
  * [RefMods](#refmods)
  * [Collections](#lora)
  * [Turbo (Acceleration LoRA)](#checkpoints)
* [ComfyUI Nodes](#nodes)
  * [Custom Node Collections](#nodes)
  * [Special Stuff](#nodes)
* [Guides & Tutorials](#guides)
* [Workflow & Technical Notes](#wf)
  * [ComfyUI](#wf-comfyui)

</details>

<a id="intro"></a>

## Intro

* [MiniMax-H3 official model card](https://huggingface.co/MiniMaxAI/MiniMax-H3)
* ComfyUI official [blogpost](https://blog.comfy.org/p/minimax-h3-day-0-support-in-comfyui)
* [ComfyUI tutorials for MiniMax-H3](https://docs.comfy.org/tutorials/video/minimax/minimax-h3)
* [Video Prompt Writing Guide (Base)](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md)
* [Video Prompt Writing Guide (Reference)](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md)

<a id="models"></a>

## ▓ Models

MiniMax-H3 is a general-purpose, omni-modal generative system by [MiniMaxAI](https://huggingface.co/MiniMaxAI/MiniMax-H3). It supports unified understanding of multimodal contexts composed of text, images, video, and audio, and can generate video with native stereo audio at resolutions up to 2K and durations of up to 15 seconds. The model has two variants: **FL2VA** (first-and-last-frame mode) and **Ref2VA** (omni-reference mode).

<a id="checkpoints"></a>

### ▣ Checkpoints

Official and ComfyUI-repackaged model files.

* **[MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3)** - Official repository.
* **[Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)** - ComfyUI-repackaged model files.

| Variant | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| FL2VA | `minimax_h3_fl2va` | ![bf16][badge-bf16] | 61.73 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_bf16.safetensors) |
| FL2VA | `minimax_h3_fl2va` | ![int8][badge-int8] | 31.70 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors) |
| FL2VA | `minimax_h3_fl2va_pruned` | ![bf16][badge-bf16] | 37.46 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_bf16.safetensors) |
| FL2VA | `minimax_h3_fl2va_pruned` | ![fp8][badge-fp8] | 19.52 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_fp8_scaled.safetensors) |
| FL2VA | `minimax_h3_fl2va_pruned` | ![int8][badge-int8] | 19.53 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) |
| Ref2VA | `minimax_h3_ref2va` | ![bf16][badge-bf16] | 61.73 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_bf16.safetensors) |
| Ref2VA | `minimax_h3_ref2va` | ![int8][badge-int8] | 31.70 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors) |
| Ref2VA | `minimax_h3_ref2va_pruned` | ![bf16][badge-bf16] | 37.46 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_bf16.safetensors) |
| Ref2VA | `minimax_h3_ref2va_pruned` | ![fp8][badge-fp8] | 19.52 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_fp8_scaled.safetensors) |
| Ref2VA | `minimax_h3_ref2va_pruned` | ![int8][badge-int8] | 19.53 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |

**Model Variants:**
- **H3-Base-FL2VA** (First-and-last-frame mode): Supports zero, one, or two input images. No image input = T2V; one image = first/last-frame-to-video; two images = first-and-last-frame-to-video.
- **H3-Base-Ref2VA** (Omni-reference mode): Supports multi-modal reference inputs — up to 9 images, 3 video clips (2–15s each), 3 audio clips, max 12 files total.

### ▣ Turbo (Acceleration LoRA)

4-step / 8-step acceleration LoRAs for joint video + stereo audio. Rows needing an extra loader node or a custom sampler are marked ⚠️; `· resized` rows are compressed variants of the official weights.

| Variant | Steps | Pruned / Full | Precision | Size | Download |
| :--- | :---: | :---: | :--- | :---: | :--- |
| `fl2v v0.1` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v0.1.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-fl2v-4-step-v0-1-diffusers/minimax_h3_fl2v_turbo_4step_v0.1.safetensors) |
| `fl2v v1.0 768p` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.0_768p_bf16.safetensors) |
| `fl2v v1.0 768p · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/lightx2v-h3-fl2v-turbo-4-step-v1-0-768p/minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors) |
| `fl2v v1.0` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-fl2v-8-step-v1-0-diffusers-bf16/minimax_h3_fl2v_turbo_8step_v1.0_bf16.safetensors) |
| `fl2v v1.0 · comfyui` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/lightx2v-h3-fl2v-turbo-8-step-v1-0/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) |
| `fl2v v1.0 768p` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors) |
| `fl2v v1.0 768p · comfyui` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-fl2v-8-step-v1-0-768p-comfyui-bf16/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) |
| `fl2v v1.1 768p` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.1_768p_bf16.safetensors) |
| `fl2v v1.1 768p · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.1_768p_comfyui_bf16.safetensors) |
| `fl2v v1.2 768p` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.2_768p_bf16.safetensors) |
| `fl2v v1.2 768p · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_bf16.safetensors) |
| `ref2v v0.1` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_4step_v0.1_bf16.safetensors) |
| `ref2v v0.1 · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/lightx2v-h3-ref2v-turbo-4-step-v0-1/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) |
| `ref2v v1.0 768p` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_bf16.safetensors) |
| `ref2v v1.0 768p · comfyui` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) |
| `fl2v v1.3 768p` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.3_768p_bf16.safetensors) |
| `fl2v v1.3 768p · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.3_768p_comfyui_bf16.safetensors) |
| `fl2v v1.1 768p 8step` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.1_768p_bf16.safetensors) |
| `fl2v v1.1 768p 8step · comfyui` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.1_768p_comfyui_bf16.safetensors) |
| `ref2v 4step · SMD` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-Ref2VA-4step-ComfyUI/resolve/main/SMD-MiniMax-H3-Ref2VA-4step.safetensors) |
| `ref2v 8step · SMD` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-Ref2VA-8step-ComfyUI/resolve/main/SMD-MiniMax-H3-Ref2VA-8step.safetensors) |
| `t2va 4step · SMD` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-T2VA-4step-ComfyUI/resolve/main/SMD-MiniMax-H3-T2VA-4step.safetensors) |
| `t2va 8step · SMD` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-T2VA-8step-ComfyUI/resolve/main/SMD-MiniMax-H3-T2VA-8step.safetensors) |
| `ref2v 4step · SMD (diffusers)` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-Ref2VA-4step/resolve/main/smd_lora.safetensors) |
| `ref2v 8step · SMD (diffusers)` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-Ref2VA-8step/resolve/main/smd_lora.safetensors) |
| `t2va 4step · SMD (diffusers)` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-T2VA-4step/resolve/main/smd_lora.safetensors) |
| `t2va 8step · SMD (diffusers)` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-zjwfufu]](https://huggingface.co/zjwfufu/SMD-MiniMax-H3-T2VA-8step/resolve/main/smd_lora.safetensors) |
| `ref2v v1.0 768p 4step` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_4step_v1.0_768p_bf16.safetensors) |
| `ref2v v1.0 768p 4step · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors) |
| `ref2v v1.1 768p 8step` | 8 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_8step_v1.1_768p_bf16.safetensors) |
| `ref2v v1.1 768p 8step · comfyui` | 8 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_8step_v1.1_768p_comfyui_bf16.safetensors) |
| `fl2v v0.1 768p · SLA` | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo-SLA/resolve/main/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-sla-4-step-768p-lightx2v/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_bf16.safetensors) |
| `fl2v v1.0 768p · SLA · comfyui` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo-SLA/resolve/main/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_comfyui_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-sla-4-step-768p-comfyui/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_comfyui_bf16.safetensors) |
| `fl2v DasiwaREF2VAHybridV1 · curveproj1025 (T8)` · ConvRot | 4 | Full | ![int8][badge-int8] | 757.9 MB | [![][gh-t8star]](https://huggingface.co/t8star/Minimax-H3-Dasiwa-V1-Hybird-4steps/resolve/main/minimax_h3_turbo_4%E6%AD%A5%E5%8A%A0%E9%80%9F_DasiwaREF2VAHybridV1_curveproj1025_compat_v001-T8.safetensors) |
| `fl2v 8-step merge 0821` | 4→8 | Full | ![bf16][badge-bf16] | 1.96 GB | [![][gh-sonnybox]](https://huggingface.co/sonnybox/MiniMax-H3_experimental/resolve/main/loras/minimax_h3_fl2v_lightx2v_turbo_8step_merge_0821_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/fl2v-turbo-8-step-merge-0821/minimax_h3_fl2v_lightx2v_turbo_8step_merge_0821_bf16.safetensors) |
| `lightx2v v0.1` | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/MiniMax-H3_comfy/resolve/main/loras/minimax_h3_fl2v_lightx2v_turbo_4step_v0.1_comfy.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/lightx2v-turbo-fl2v-4-step-v0-1-comfyui-full-rank/minimax_h3_fl2v_lightx2v_turbo_4step_v0.1_comfy.safetensors) |
| `lightx2v v0.1 · resized` | 4 | Full | ![bf16][badge-bf16] | 300 MB | [![][gh-Kijai]](https://huggingface.co/Kijai/MiniMax-H3_comfy/resolve/main/loras/minimax_h3_fl2v_lightx2v_turbo_4step_v0.1_comfy_resized_avg_rank_21_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/lightx2v-turbo-fl2v-4-step-v0-1-comfyui-resized-rank-21/minimax_h3_fl2v_lightx2v_turbo_4step_v0.1_comfy_resized_avg_rank_21_bf16.safetensors) |
| `fl2v` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_4step.safetensors) |
| `fl2v ema` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_4step_ema.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-v1-initial-ema/minimax_h3_turbo_4step_ema.safetensors) |
| `fl2v ckpt500` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_4step_ckpt500.safetensors) |
| `fl2v ema ckpt500` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_4step_ema_ckpt500.safetensors) |
| `fl2v ckpt850` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_4step_ckpt850.safetensors) |
| `fl2v ema ckpt850` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_4step_ema_ckpt850.safetensors) |
| `fl2v v4 step600` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_v4_step600.safetensors) |
| `fl2v v4 step600 ema` | 4 | Full | ![bf16][badge-bf16] | 744 MB | [![][gh-larryvrh]](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/resolve/main/minimax_h3_turbo_v4_step600_ema.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-v4-600-ema/minimax_h3_turbo_v4_step600_ema.safetensors) |
| `fl2v pruned` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_4step_pruned_comfyui.safetensors) |
| `fl2v pruned ema` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_4step_ema_pruned_comfyui.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/turbo-4-step-preview-ema-pruned-conversion/minimax_h3_turbo_4step_ema_pruned_comfyui.safetensors) |
| `fl2v pruned ckpt500` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_4step_ckpt500_pruned_comfyui.safetensors) |
| `fl2v pruned ema ckpt500` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_4step_ema_ckpt500_pruned_comfyui.safetensors) |
| `fl2v pruned ckpt850` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_4step_ckpt850_pruned_comfyui.safetensors) |
| `fl2v pruned ema ckpt850` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_4step_ema_ckpt850_pruned_comfyui.safetensors) |
| `fl2v pruned v4 step600` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_v4_step600_pruned_comfyui.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/turbo-v4-step-600-pruned-conversion/minimax_h3_turbo_v4_step600_pruned_comfyui.safetensors) |
| `fl2v pruned v4 step600 ema` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-turbo-v4-step-600-ema/minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors) |
| `fl2v v0.1 768p · SLA · resized r28` | 4 | Full | ![bf16][badge-bf16] | 375 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_comfyui_resized_avg_rank_28_bf16.safetensors) |
| `fl2v v0.1 768p · SLA · resized r64` | 4 | Full | ![bf16][badge-bf16] | 891 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_comfyui_resized_avg_rank_64_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/fl2v-turbo-4-step-v0-1-768p-sla-rank-64/minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_comfyui_resized_avg_rank_64_bf16.safetensors) |
| `fl2v v1.0 768p · resized r21` | 4 | Full | ![bf16][badge-bf16] | 284 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_resized_avg_rank_21_bf16.safetensors) |
| `fl2v v1.0 · resized r21` | 8 | Full | ![bf16][badge-bf16] | 312 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_resized_avg_rank_21_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/fl2v-turbo-8-step-v1-0-rank-21/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_resized_avg_rank_21_bf16.safetensors) |
| `fl2v v1.1 768p · resized r28` | 4 | Full | ![bf16][badge-bf16] | 376 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v1.1_768p_comfyui_resized_avg_rank_28_bf16.safetensors) |
| `fl2v v1.1 768p · resized r64` | 4 | Full | ![bf16][badge-bf16] | 892 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v1.1_768p_comfyui_resized_avg_rank_64_bf16.safetensors) |
| `fl2v v1.2 768p · resized r20` | 4 | Full | ![bf16][badge-bf16] | 291 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_resized_avg_rank_20_bf16.safetensors) |
| `fl2v v1.2 768p · resized r64` | 4 | Full | ![bf16][badge-bf16] | 929 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_resized_avg_rank_64_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/fl2v-turbo-4-step-v1-2-768p-rank-64/minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_resized_avg_rank_64_bf16.safetensors) |
| `fl2v v1.0 768p 8-step · resized r20` | 8 | Full | ![bf16][badge-bf16] | 291 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_resized_avg_rank_20_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/fl2v-turbo-8-step-v1-0-768p-rank-20/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_resized_avg_rank_20_bf16.safetensors) |
| `fl2v v1.0 768p 8-step · resized r64` | 8 | Full | ![bf16][badge-bf16] | 927 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_resized_avg_rank_64_bf16.safetensors) |
| `ref2v v0.1 · resized r21` | 4 | Full | ![bf16][badge-bf16] | 312 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_resized_avg_rank_21_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/ref2v-turbo-4-step-v0-1-rank-21/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_resized_avg_rank_21_bf16.safetensors) |
| `ref2v v1.0 768p 8-step · resized r20` | 8 | Full | ![bf16][badge-bf16] | 291 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_resized_avg_rank_20_bf16.safetensors) |
| `ref2v v1.0 768p 8-step · resized r64` | 8 | Full | ![bf16][badge-bf16] | 933 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_resized_avg_rank_64_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/ref2v-turbo-8-step-v1-0-768p-rank-64/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_resized_avg_rank_64_bf16.safetensors) |
| `HyperFlow 8-step v1.0` · official · ⚠️ needs the HyperFlow loader | 8 | Full | ![bf16][badge-bf16] | 2.60 GB | [![][gh-videorebirth]](https://huggingface.co/videorebirth/hyperflow/resolve/main/minimax_h3_hyperflow_8step_v1.0.safetensors) |
| `HyperFlow 8-step v1.0` · ComfyUI conversion | 8 | Full | ![bf16][badge-bf16] | 3.66 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_hyperflow_8step_v1.0_comfyui_bf16.safetensors) |
| `HyperFlow 8-step v1.0` · ComfyUI · resized r20 | 8 | Full | ![bf16][badge-bf16] | 303 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_hyperflow_8step_v1.0_comfyui_bf16_resized_avg_rank_20_bf16.safetensors) |
| `HyperFlow 8-step v1.0` · ComfyUI pruned | 8 | Pruned | ![bf16][badge-bf16] | 3.64 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_hyperflow_8step_v1.0_comfyui_pruned_bf16.safetensors) |
| `HyperFlow 8-step v1.0` · ComfyUI pruned · resized r20 | 8 | Pruned | ![bf16][badge-bf16] | 301 MB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/minimax_h3_hyperflow_8step_v1.0_comfyui_pruned_bf16_resized_avg_rank_20_bf16.safetensors) |
| `fl2v VDN-H3 8-step DMD extract` · experimental | 8 | Full | ![bf16][badge-bf16] | 2.12 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/experimental/minimax_h3_dmd_8step_turbo.safetensors) |
| `fl2v VDN-H3 8-step DMD extract · pruned` | 8 | Pruned | ![bf16][badge-bf16] | 2.13 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/experimental/minimax_h3_dmd_fl2va_8step_turbo_pruned.safetensors) |
| `ref2v VDN-H3 8-step DMD extract · pruned` | 8 | Pruned | ![bf16][badge-bf16] | 2.13 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/experimental/minimax_h3_dmd_ref2va_8step_turbo_pruned.safetensors) |
| `fl2v TaoMate 3-step EMA` · experimental | 3 | Pruned | ![bf16][badge-bf16] | 2.31 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI/resolve/main/experimental/minimax_h3_taomate_fl2va_3step_ema_comfyui.safetensors) |
| `FLF HardGravy 6-step turbo merge v0.1` | 6 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-HardGravy2]](https://huggingface.co/HardGravy2/Minimax_H3_FLF_HardGravy_6_Step_Turbo_Merge/resolve/main/h3_hard_gravy_6stepturbo_r64_v0.1.safetensors) |
| `FLF HardGravy 6-step turbo merge v1.0` | 6 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-HardGravy2]](https://huggingface.co/HardGravy2/Minimax_H3_FLF_HardGravy_6_Step_Turbo_Merge/resolve/main/h3_hard_gravy_6stepturbo_r64_v1.0.safetensors) |
| `fl2v v0.1 · comfy fro v4` | 4 | Full | ![bf16][badge-bf16] | 542 MB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/minimax_h3_fl2v_lightx2v_turbo_4step_v0.1_comfy_fro_v4.safetensors) |
| `fl2v dareties v4 step600 · comfy fro` | 4→8 | Full | ![bf16][badge-bf16] | 827 MB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/minimax_h3_fl2v_lightx2v_v0.1_dareties_v4_step600_comfy_fro.safetensors) |
| `fl2v 4→8-step dareties · v0.1–v1.0 768p` | 4→8 | Full | ![bf16][badge-bf16] | 1.97 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/experimental/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties.safetensors) |
| `fl2v 4→8-step dareties · fro095` | 4→8 | Full | ![bf16][badge-bf16] | 972 MB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/experimental/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_fro095.safetensors) |
| `fl2v 4→8-step dareties fro095 · native port` | 4→8 | Full | ![bf16][badge-bf16] | 911 MB | [![][gh-Rkss]](https://huggingface.co/Rkss/Minimax_h3_fl2v_lightx2v_turbo_4to8step_768p_v4_step600_dareties_native/resolve/main/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_fro095_native.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/h3-turbo-4-8-step-native-port/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_fro095_native.safetensors) |
| `fl2v 4→8-step dareties fro095 · native pruned` | 4→8 | Pruned | ![bf16][badge-bf16] | 819 MB | [![][gh-Rkss]](https://huggingface.co/Rkss/Minimax_h3_fl2v_lightx2v_turbo_4to8step_768p_v4_step600_dareties_native/resolve/main/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_fro095_pruned.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/h3-turbo-4-8-step-adaln-pruned/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_fro095_pruned.safetensors) |
| `fl2v multistep delta cwb 7-contrib fro0995 · native pruned` | 4→8 | Pruned | ![bf16][badge-bf16] | 1.4 GB | [![][gh-Rkss]](https://huggingface.co/Rkss/Minimax_h3_fl2v_lightx2v_turbo_4to8step_768p_v4_step600_dareties_native/resolve/main/minimax_h3_fl2va_turbo_multistep_v4_step600_delta_cwb_7_contrib_fro0995_pruned.safetensors) |
| `fl2v turbo silver dareties · full v1` | 4→8 | Full | ![bf16][badge-bf16] | 791 MB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/silver_official_releases/minimax_h3_fl2v_turbo_silver_dareties_comfy_full_v1.safetensors) |
| `fl2v turbo silver dareties · pruned v1` | 4→8 | Pruned | ![bf16][badge-bf16] | 730 MB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/silver_official_releases/minimax_h3_fl2v_turbo_silver_dareties_comfy_pruned_v1.safetensors) |
| `lightx2v hybrid 4→8-step Turbo r48` · Shenanigans | 4→8 | Full | ![bf16][badge-bf16] | 900 MB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/MinimaxH3-Turbo_Shenanigans/resolve/main/lightx2v_hybrid-4to8step-Turbo_r48.safetensors) |
| `lightx2v hybrid 4→8-step full-fusion Turbo` · Shenanigans | 4→8 | Pruned | ![bf16][badge-bf16] | 4.15 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/MinimaxH3-Turbo_Shenanigans/resolve/main/lightx2v_hybrid-4to8step-full-fusion_Turbo_pruned.safetensors) |
| `fl2v pruned ckpt500 V1` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Turbo-Lora-Pruned-ComfyUI/resolve/main/minimax_h3_turbo_4step_ckpt500_V1.safetensors) |
| `fl2v pruned ckpt600 V4` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Turbo-Lora-Pruned-ComfyUI/resolve/main/minimax_h3_turbo_4step_ckpt600_V4.safetensors) |
| `fl2v pruned ckpt600 ema V4` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Turbo-Lora-Pruned-ComfyUI/resolve/main/minimax_h3_turbo_4step_ckpt600_ema_V4.safetensors) |
| `fl2v pruned ckpt850 V1` | 4 | Pruned | ![bf16][badge-bf16] | 592 MB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Turbo-Lora-Pruned-ComfyUI/resolve/main/minimax_h3_turbo_4step_ckpt850_V1.safetensors) |
| `fl2v` | 4 | Full | ![bf16][badge-bf16] | 717 MB | [![][gh-joyfox]](https://huggingface.co/joyfox/MiniMax-H3-Turbo/resolve/main/minimax_h3_fl2va_4step_lora.safetensors) |
| `fl2v step 100` | 8 NFE | Full | ![bf16][badge-bf16] | 738 MB | [![][gh-tutututututu]](https://huggingface.co/tutututututu/Tutu-MiniMax-H3-AudioVideo-20to8-NFE-LoRA/resolve/main/comfyui/tutu-t8-minimax-h3-av-20to8-nfe-lora-step000100-bf16-comfyui.safetensors) |
| `fl2v step 200` | 8 NFE | Full | ![bf16][badge-bf16] | 738 MB | [![][gh-tutututututu]](https://huggingface.co/tutututututu/Tutu-MiniMax-H3-AudioVideo-20to8-NFE-LoRA/resolve/main/comfyui/tutu-t8-minimax-h3-av-20to8-nfe-lora-step000200-bf16-comfyui.safetensors) |
| `fl2v step 300` | 8 NFE | Full | ![bf16][badge-bf16] | 738 MB | [![][gh-tutututututu]](https://huggingface.co/tutututututu/Tutu-MiniMax-H3-AudioVideo-20to8-NFE-LoRA/resolve/main/comfyui/tutu-t8-minimax-h3-av-20to8-nfe-lora-step000300-bf16-comfyui.safetensors) |
| `fl2v 4-step acceleration` · ConvRot · ⚠️ needs dual-clock sampler or 8–10 steps | 4 | Full | ![int8][badge-int8] | 779.9 MB | [![][gh-t8star]](https://huggingface.co/t8star/minimax-h3-4step-turbo-loras-comfyui-exp/resolve/main/minimax_h3_turbo_4%E6%AD%A5%E5%8A%A0%E9%80%9F_comfyui.safetensors) |
| `fl2v 4-step acceleration ema` · ConvRot | 4 | Full | ![int8][badge-int8] | 779.9 MB | [![][gh-t8star]](https://huggingface.co/t8star/minimax-h3-4step-turbo-loras-comfyui-exp/resolve/main/minimax_h3_turbo_4%E6%AD%A5%E5%8A%A0%E9%80%9Fema_comfyui.safetensors) |
| `fl2v v4 step600 (T8-convert)` · ConvRot | 4 | Full | ![int8][badge-int8] | 779.9 MB | [![][gh-t8star]](https://huggingface.co/t8star/minimax-h3-4step-turbo-loras-comfyui-exp/resolve/main/minimax_h3_turbo_v4_step600_comfyui_T8-convert.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/turbo-v4-step-600-comfyui-convert/minimax_h3_turbo_v4_step600_comfyui_T8-convert.safetensors) |
| `lightx2v v0.1 · alpha8 T8-convert` · ConvRot · ⚠️ needs dual-clock sampler or 8–10 steps  | 4 | Full | ![int8][badge-int8]| 1.96 GB | [![][gh-t8star]](https://huggingface.co/t8star/minimax_h3_fl2v_turbo_4step_v0.1_comfyui_alpha8-T8-convert/resolve/main/minimax_h3_fl2v_turbo_4step_v0.1_comfyui_alpha8-T8-convert.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/lightx2v-turbo-4-step-alpha-8-comfyui-convert/minimax_h3_fl2v_turbo_4step_v0.1_comfyui_alpha8-T8-convert.safetensors) |
| `fl2v 10ErosMax test4 · 4-step curveproj1025 (T8)` · ConvRot · ⚠️ needs dual-clock sampler or 8–10 steps  | 4 | Pruned | ![int8][badge-int8] | 794.9 MB | [![][gh-t8star]](https://huggingface.co/t8star/minimax_h3_turbo_4step_10ErosMax_test4_pruned_curveproj1025_T8/resolve/main/minimax_h3_turbo_4step_10ErosMax_test4_pruned_curveproj1025_exp_v001-T8.safetensors) |
| `fl2v 10ErosMax test4 · 4-step curveproj1025` | 4 | Pruned | ![int8][badge-int8] | 794.9 MB | [![][gh-t8star]](https://huggingface.co/t8star/minimax_h3_turbo_4step_10ErosMax_test4_pruned_curveproj1025_T8/resolve/main/minimax_h3_turbo_4step_10ErosMax_test4_pruned_curveproj1025_exp_v001.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/h3-turbo-4-step-10eros-pruned-curve-projection-exp-v001/minimax_h3_turbo_4step_10ErosMax_test4_pruned_curveproj1025_exp_v001.safetensors) |
| `fl2v 10ErosMax test4 · 8-step v1.0` · ConvRot | 8 | Pruned | ![int8][badge-int8]  | 1.96 GB | [![][gh-t8star]](https://huggingface.co/t8star/minimax_h3_turbo_4step_10ErosMax_test4_pruned_curveproj1025_T8/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_10ErosMax_beta1_pruned_compat_v001_T8.safetensors) |
| `fl2v CMF · full` | 4 | Full | Q4TP (CMF) | 25.20 GB | [![][gh-infosave]](https://huggingface.co/infosave/MiniMax-H3-Turbo-cmf/resolve/main/mmh3-turbo-q4tp.cmf) |
| `fl2v CMF · FL2VA` | 4 | Full | Q4TP (CMF) | 25.70 GB | [![][gh-infosave]](https://huggingface.co/infosave/MiniMax-H3-Turbo-cmf/resolve/main/mmh3-turbo-fl2va-q4tp.cmf) |
| `fl2v CMF · FL2VA (smaller)` | 4 | Full | Q2TP (CMF) | 20.12 GB | [![][gh-infosave]](https://huggingface.co/infosave/MiniMax-H3-Turbo-cmf/resolve/main/mmh3-turbo-fl2va-q2tp.cmf) |
| `fl2v v1.0 768p` · ConvRot · needs ComfyUI-LoraInt8Loader | 4 | Full | ![int8][badge-int8]  | 991 MB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax_h3_fl2v_lightx2v_4step_int8-convrot_comfy/resolve/main/minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16_int8convrot.safetensors) |
| `fl2v v1.0` · ConvRot · needs ComfyUI-LoraInt8Loader | 8 | Full | ![int8][badge-int8] | 991 MB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax_h3_fl2v_lightx2v_4step_int8-convrot_comfy/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16_int8convrot.safetensors) |
| `lightx2v v0.1 · int8` · ConvRot · needs ComfyUI-LoraInt8Loader | 4 | Full | ![int8][badge-int8] | 991 MB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax_h3_fl2v_lightx2v_4step_int8-convrot_comfy/resolve/main/minimax_h3_lightx2v_turbo_4step_v0.1_comfy_int8convrot.safetensors) |
| `flashgen v1.0 768p` · T2VA · ⚠️ Ascend NPU / MindIE-SD / vllm-omni target (merge via `merge_lora_ckpt.py`) | 4 | Full | ![bf16][badge-bf16] | 1.26 GB | [![][gh-Beidouqixing]](https://huggingface.co/Beidouqixing/minimax-h3-4step-lora-flashgen/resolve/main/minimax_h3_4step_lora_flashgen_v1.0_768p_bf16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/minimax-h3-4-step-flashgen-lora/minimax_h3_4step_lora_flashgen_v1.0_768p_bf16.safetensors) |
| `fl2va Acc 8-step` · PDD (Parallel Decoding Distillation) | 8 NFE | Full | ![bf16][badge-bf16] | 1.28 GB | [![][gh-alibaba-pai]](https://huggingface.co/alibaba-pai/MiniMax-H3-Acc-LoRAs/resolve/main/MiniMax-H3-FL2VA-Acc-8Step.safetensors) |
| `ref2va Acc 8-step` · PDD (Parallel Decoding Distillation) | 8 NFE | Full | ![bf16][badge-bf16] | 1.28 GB | [![][gh-alibaba-pai]](https://huggingface.co/alibaba-pai/MiniMax-H3-Acc-LoRAs/resolve/main/MiniMax-H3-Ref2VA-Acc-8Step.safetensors) |
| `fl2v PDD step2500` · ComfyUI 8-NFE ⚠️ needs the ComfyUI-MiniMax-H3-PDD node pack | 8 NFE | Full | ![bf16][badge-bf16] | 1.32 GB | [![][gh-maxsssssss]](https://huggingface.co/maxsssssss/MiniMax-H3-PDD-LoRA/resolve/main/comfy/MiniMax-H3-PDD-step2500-8nfe.safetensors) |
| `fl2v PDD step2500 ema` · ComfyUI 8-NFE ⚠️ needs the ComfyUI-MiniMax-H3-PDD node pack | 8 NFE | Full | ![bf16][badge-bf16] | 1.32 GB | [![][gh-maxsssssss]](https://huggingface.co/maxsssssss/MiniMax-H3-PDD-LoRA/resolve/main/comfy/MiniMax-H3-PDD-step2500-ema-8nfe.safetensors) |
| `fl2v PDD step2500` · raw pair (LoRA + MultiStepHeads) ⚠️ needs the author's own scripts | 8 NFE | Full | ![bf16][badge-bf16] | 2.56 GB | [![][gh-maxsssssss]](https://huggingface.co/maxsssssss/MiniMax-H3-PDD-LoRA/resolve/main/pdd.safetensors) ┊ [![][gh-maxsssssss]](https://huggingface.co/maxsssssss/MiniMax-H3-PDD-LoRA/resolve/main/pdd_ema.safetensors) |
| `PDD 8-step` · Ref2VA baked · pruned + with heads · native ComfyUI (PR #17157) | 8 NFE | Pruned | ![int8][badge-int8] | 19.61 GB | [![][gh-aptech0081]](https://huggingface.co/aptech0081/MiniMax-H3-PDD-ComfyUI/resolve/main/minimax_h3_ref2va_pruned_pdd_acc_8step_baked_with_heads_int8_convrot.safetensors) |
| `PDD 8-step` · Ref2VA baked · full + with heads · native ComfyUI (PR #17157) | 8 NFE | Full | ![int8][badge-int8] | 31.78 GB | [![][gh-aptech0081]](https://huggingface.co/aptech0081/MiniMax-H3-PDD-ComfyUI/resolve/main/minimax_h3_ref2va_pdd_acc_8step_baked_with_heads_int8_convrot.safetensors) |
| `PDD 8-step` · Ref2VA baked · without heads ⚠️ needs the PDD-Acc node pack | 8 NFE | Full | ![int8][badge-int8] | 31.70 GB | [![][gh-aptech0081]](https://huggingface.co/aptech0081/MiniMax-H3-PDD-ComfyUI/resolve/main/minimax_h3_ref2va_pdd_acc_8step_baked_without_heads_int8_convrot.safetensors) |
| `PDD 8-step` · FL2VA trunk + head bank ⚠️ needs the PDD-Acc node pack | 8 NFE | Full | ![bf16][badge-bf16] | 1.54 GB | [![][gh-aptech0081]](https://huggingface.co/aptech0081/MiniMax-H3-PDD-ComfyUI/resolve/main/minimax_h3_fl2va_pdd_acc_8step_comfyui.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/pdd-acc-8-step-fl2va/minimax_h3_fl2va_pdd_acc_8step_comfyui.safetensors) |
| `PDD 8-step` · Ref2VA trunk + head bank ⚠️ needs the PDD-Acc node pack | 8 NFE | Full | ![bf16][badge-bf16] | 1.54 GB | [![][gh-aptech0081]](https://huggingface.co/aptech0081/MiniMax-H3-PDD-ComfyUI/resolve/main/minimax_h3_ref2va_pdd_acc_8step_comfyui.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/pdd-acc-8-step-ref2va/minimax_h3_ref2va_pdd_acc_8step_comfyui.safetensors) |
| `ref2va PTD 8-step` · PTD ⚠️ needs the PTD node packs | 8 NFE | Full | ![bf16][badge-bf16] | 10.35 GB | [![][gh-taobao--content--ai]](https://huggingface.co/taobao-content-ai/MiniMax-H3-PTD-LoRAs/resolve/main/MiniMax-H3-Ref2VA-PTD-8Step.safetensors) |
| `ref2va PTD 4-step` · PTD ⚠️ needs the PTD node packs | 4 NFE | Full | ![bf16][badge-bf16] | 5.20 GB | [![][gh-taobao--content--ai]](https://huggingface.co/taobao-content-ai/MiniMax-H3-PTD-LoRAs/resolve/main/MiniMax-H3-Ref2VA-PTD-4Step.safetensors) |
| `ref2va PTD RefAsymOPD 8-step` · PTD + RefAsymOPD ⚠️ needs the PTD node packs | 8 NFE | Full | ![bf16][badge-bf16] | 10.35 GB | [![][gh-taobao--content--ai]](https://huggingface.co/taobao-content-ai/MiniMax-H3-PTD-RefAsymOPD-LoRAs/resolve/main/MiniMax-H3-Ref2VA-PTD-RefAsymOPD-8Step.safetensors) |
| `ref2va PTD RefAsymOPD 6-step` · PTD + RefAsymOPD ⚠️ needs the PTD node packs | 6 NFE | Full | ![bf16][badge-bf16] | 7.74 GB | [![][gh-taobao--content--ai]](https://huggingface.co/taobao-content-ai/MiniMax-H3-PTD-RefAsymOPD-LoRAs/resolve/main/MiniMax-H3-Ref2VA-PTD-RefAsymOPD-6Step.safetensors) |
| `ref2va PTD 8-step` · rank 64 ⚠️ BF16 rank-pruned, not quantized | 8 NFE | Full | ![bf16][badge-bf16] | 5.20 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-PTD-LoRAs-Quantized-ComfyUI/resolve/main/MiniMax-H3-Ref2VA-PTD-8Step_r64.safetensors) |
| `ref2va PTD 8-step` · rank 32 ⚠️ BF16 rank-pruned, not quantized | 8 NFE | Full | ![bf16][badge-bf16] | 2.62 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-PTD-LoRAs-Quantized-ComfyUI/resolve/main/MiniMax-H3-Ref2VA-PTD-8Step_r32.safetensors) |
| `ref2va PTD 4-step` · rank 64 ⚠️ BF16 rank-pruned, not quantized | 4 NFE | Full | ![bf16][badge-bf16] | 2.62 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-PTD-LoRAs-Quantized-ComfyUI/resolve/main/MiniMax-H3-Ref2VA-PTD-4Step_r64.safetensors) |
| `ref2va PTD 4-step` · rank 32 ⚠️ BF16 rank-pruned, not quantized | 4 NFE | Full | ![bf16][badge-bf16] | 1.33 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-PTD-LoRAs-Quantized-ComfyUI/resolve/main/MiniMax-H3-Ref2VA-PTD-4Step_r32.safetensors) |
| `fl2v Dense 4-step v1` · ComfyUI-pruned | 4 | Pruned | ![bf16][badge-bf16] | 1018 MB | [![][gh-Hippotes]](https://huggingface.co/Hippotes/MiniMax-H3-Experiments/resolve/main/FastH3-Dense-4-step-v1-LoRA-ComfyUI-pruned.safetensors) |
| `fl2v VSA-DataFree 4-step` · ⚠️ needs [companion node](https://github.com/barelymining/ComfyUI-MiniMax-H3-FastVideo) | 4 | Pruned | ![bf16][badge-bf16] | 2.05 GB | [![][gh-barelymining]](https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo/resolve/main/fasth3_vsa_4-steps-v5.safetensors) + [gate 3.59 GB](https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo/resolve/main/fasth3_vsa_gate.safetensors) |
| `fl2v FastH3-Preview v0.2 extract · pruned r128 (recommended)` | 4 | Pruned | ![fp16][badge-fp16] | 1.24 GB | [![][gh-drozbay]](https://huggingface.co/drozbay/MiniMax-H3-FastH3-Preview-LoRA/resolve/main/loras/minimax_h3_fl2va_fasth3_preview_v0.2_lora_pruned_rank128_fp16.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/fasth3-preview-v0-2-4-step-lora-pruned-rank-128/minimax_h3_fl2va_fasth3_preview_v0.2_lora_pruned_rank128_fp16.safetensors) |
| `fl2v FastH3-Preview v0.2 extract · pruned r64` | 4 | Pruned | ![fp16][badge-fp16] | 678 MB | [![][gh-drozbay]](https://huggingface.co/drozbay/MiniMax-H3-FastH3-Preview-LoRA/resolve/main/loras/minimax_h3_fl2va_fasth3_preview_v0.2_lora_pruned_rank64_fp16.safetensors) |
| `fl2v FastH3-Preview v0.2 extract · full r256` | 4 | Full | ![fp16][badge-fp16] | 4.71 GB | [![][gh-drozbay]](https://huggingface.co/drozbay/MiniMax-H3-FastH3-Preview-LoRA/resolve/main/loras/minimax_h3_fl2va_fasth3_preview_v0.2_lora_full_max256_avg253_fp16.safetensors) |
| `DMAD 4-step` · paper checkpoint · ⚠️ needs the DMAD inference script | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-ZhengmingYu]](https://huggingface.co/ZhengmingYu/DMAD/resolve/main/minimax_h3/dmad_minimax_h3_4step_lora_critic.safetensors) |
| `DMAD 4-step` · full-critic variant · ⚠️ needs the DMAD inference script | 4 | Full | ![bf16][badge-bf16] | 1.29 GB | [![][gh-ZhengmingYu]](https://huggingface.co/ZhengmingYu/DMAD/resolve/main/minimax_h3/dmad_minimax_h3_4step_full_critic.safetensors) |
| `DMAD 4-step` · ComfyUI layout · lora_critic | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-ZhengmingYu]](https://huggingface.co/ZhengmingYu/DMAD/resolve/main/minimax_h3/dmad_minimax_h3_4step_lora_critic_comfyui.safetensors) |
| `DMAD 4-step` · ComfyUI layout · full_critic | 4 | Full | ![bf16][badge-bf16] | 1.82 GB | [![][gh-ZhengmingYu]](https://huggingface.co/ZhengmingYu/DMAD/resolve/main/minimax_h3/dmad_minimax_h3_4step_full_critic_comfyui.safetensors) |
| `CROWN HyperPDMD-HD · fl2va r38` | 3–4 | Pruned | ![bf16][badge-bf16] | 346.7 MB | [![][gh-S3ckn11g0r]](https://huggingface.co/S3ckn11g0r/CROWN-MiniMax-H3-HyperPDMD-HD-3-4Step-LoRA/resolve/main/CROWN_MiniMax_H3_HyperPDMD_HD_FL2VA_3_4Step_r38.safetensors) |
| `CROWN HyperPDMD-HD · ref2va r38` | 3–4 | Pruned | ![bf16][badge-bf16] | 340.3 MB | [![][gh-S3ckn11g0r]](https://huggingface.co/S3ckn11g0r/CROWN-MiniMax-H3-HyperPDMD-HD-3-4Step-LoRA/resolve/main/CROWN_MiniMax_H3_HyperPDMD_HD_Ref2VA_3_4Step_r38.safetensors) |
| `CROWN HyperPDMD-HD · fl2va r64 full` | 3–4 | Full | ![bf16][badge-bf16] | 591.6 MB | [![][gh-S3ckn11g0r]](https://huggingface.co/S3ckn11g0r/CROWN-MiniMax-H3-HyperPDMD-HD-3-4Step-LoRA/resolve/main/full_rank64/CROWN_MiniMax_H3_HyperPDMD_HD_FL2VA_3_4Step_r64_full.safetensors) |
| `CROWN HyperPDMD-HD · ref2va r64 full` | 3–4 | Full | ![bf16][badge-bf16] | 591.6 MB | [![][gh-S3ckn11g0r]](https://huggingface.co/S3ckn11g0r/CROWN-MiniMax-H3-HyperPDMD-HD-3-4Step-LoRA/resolve/main/full_rank64/CROWN_MiniMax_H3_HyperPDMD_HD_Ref2VA_3_4Step_r64_full.safetensors) |
| `v4+rl_s3` | 8 | Full | ![bf16][badge-bf16] | 1.30 GB | [![][gh-ModelsLab]](https://huggingface.co/ModelsLab/MiniMax-H3-Turbo-RL/resolve/main/minimax_h3_turbo_v4_rl_s3.safetensors) |
| `v4+rl_s5` | 8 | Full | ![bf16][badge-bf16] | 1.30 GB | [![][gh-ModelsLab]](https://huggingface.co/ModelsLab/MiniMax-H3-Turbo-RL/resolve/main/minimax_h3_turbo_v4_rl_s5.safetensors) |
| `v4+rl_s6_step33` | 8 | Full | ![bf16][badge-bf16] | 1.30 GB | [![][gh-ModelsLab]](https://huggingface.co/ModelsLab/MiniMax-H3-Turbo-RL/resolve/main/minimax_h3_turbo_v4_rl_s6_step33.safetensors) |
| `ref2v fusion 4-step` | 4 | Full | ![bf16][badge-bf16] | 3.52 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_4step_v1.0.safetensors) |
| `ref2v fusion 4-step · comfyui` | 4 | Full | ![bf16][badge-bf16] | 4.85 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_4step_v1.0_comfyui.safetensors) |
| `ref2v fusion 4-step lite r32` | 4 | Full | ![bf16][badge-bf16] | 0.62 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32.safetensors) |
| `ref2v fusion 4-step lite · comfyui` | 4 | Full | ![bf16][badge-bf16] | 0.75 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_comfyui.safetensors) |
| `ref2v fusion 4-step pruned · comfyui` | 4 | Pruned | ![bf16][badge-bf16] | 4.86 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_pruned_comfyui.safetensors) |
| `ref2v fusion 4-step lite pruned · comfyui` | 4 | Pruned | ![bf16][badge-bf16] | 0.76 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors) |
| `ref2v fusion 8-step` | 8 | Full | ![bf16][badge-bf16] | 3.52 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_8step_v1.0.safetensors) |
| `ref2v fusion 8-step · comfyui` | 8 | Full | ![bf16][badge-bf16] | 4.85 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_8step_v1.0_comfyui.safetensors) |
| `ref2v fusion 8-step lite r32` | 8 | Full | ![bf16][badge-bf16] | 0.62 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32.safetensors) |
| `ref2v fusion 8-step lite · comfyui` | 8 | Full | ![bf16][badge-bf16] | 0.75 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_comfyui.safetensors) |
| `ref2v fusion 8-step pruned · comfyui` | 8 | Pruned | ![bf16][badge-bf16] | 4.86 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_pruned_comfyui.safetensors) |
| `ref2v fusion 8-step lite pruned · comfyui` | 8 | Pruned | ![bf16][badge-bf16] | 0.76 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors) |
| `hybrid b25-49 · SweetsmileV2` | few-step | Full | ![bf16][badge-bf16] | 4.36 GB | [![][gh-SweetSmile]](https://huggingface.co/SweetSmile/MiniMax-H3-Hybrid-sweetsmile-LoRA/resolve/main/minimax_h3_hybrid_b25_49-SweetsmileV2-bf16.safetensors) |
| `hybrid b25-49 · SweetsmileV3` | few-step | Full | ![bf16][badge-bf16] | 4.30 GB | [![][gh-SweetSmile]](https://huggingface.co/SweetSmile/MiniMax-H3-Hybrid-sweetsmile-LoRA/resolve/main/minimax_h3_hybrid_b25_49-SweetsmileV3-bf16.safetensors) |
| `hybrid b25-49 · smilesweetbase` | few-step | Full | ![bf16][badge-bf16] | 3.72 GB | [![][gh-SweetSmile]](https://huggingface.co/SweetSmile/MiniMax-H3-Hybrid-sweetsmile-LoRA/resolve/main/minimax_h3_hybrid_b25_49-smilesweetbase-bf16.safetensors) |
| `hybrid b25-49 · sweetsmile V1` | few-step | Full | ![bf16][badge-bf16] | 1.76 GB | [![][gh-SweetSmile]](https://huggingface.co/SweetSmile/MiniMax-H3-Hybrid-sweetsmile-LoRA/resolve/main/minimax_h3_hybrid_b25_49-sweetsmile-bf16.safetensors) |
| `SolarRenderer 4-step · fro_dyn99` | 4 | Full | ![bf16][badge-bf16] | 1.32 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/solarrenderer/solarrenderer_4step_comfy_fro_dyn99.safetensors) |
| `SolarRenderer 4-step · full` | 4 | Full | ![bf16][badge-bf16] | 5.47 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/solarrenderer/solarrenderer_4step_comfy.safetensors) |

*CROWN HyperPDMD-HD is an acceleration-and-sharpness LoRA that also restores detail on non-BF16 bases. Its repo ships nine T2V / I2V / R2V [workflows](https://huggingface.co/S3ckn11g0r/CROWN-MiniMax-H3-HyperPDMD-HD-3-4Step-LoRA/tree/main/workflows).*

*larryvrh also publishes experimental training checkpoints — see the [repo](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/tree/main).*
*[SweetSmile Hybrid b25-49](https://huggingface.co/SweetSmile/MiniMax-H3-Hybrid-sweetsmile-LoRA) — few-step acceleration LoRAs for the Hybrid (b25-49) base; V2 fixes V1's oily-sheen look. Apache-2.0.*
*ModelsLab's `v4+rl` files keep the Turbo V4 and RL adapters as exact side-by-side branches — ⚠️ load as LoRA branches, not merged into base weights. The repo also ships a 1.10 GB Ref2VA DWD head file (`minimax_h3_ref2va_dwd_head_v1.safetensors`, undocumented). MiniMax H3 Community License.*
*lightx2v **Turbo Fusion** folds its Ref2VA distillation, Pika Flex and Larry's Turbo V4 into one LoRA; ⚠️ do not stack the component LoRAs on top. `lite r32` are smaller compressed builds; `pruned/` targets pruned bases. `_comfyui` files use the ComfyUI key layout. MiniMax H3 Community License.*

*■ **DMAD** — *Distribution Matching as Adversarial Distillation* (ZhengmingYu, [arXiv:2610.02188](https://arxiv.org/abs/2610.02188), [code](https://github.com/Yzmblog/DMAD), Apache-2.0) distills a 50-step teacher into a **4-step** student. Two critic regimes ship: `lora_critic` (paper checkpoint) and `full_critic`. The Diffusers-layout originals need the repo's own `inference.py` (a custom re-noise rule the students trained with); the `_comfyui` conversions load through `LoraLoaderModelOnly` at strength 1.0, cfg 1.0, shift 12 / audio shift 2, with the `lcm` sampler and `simple` scheduler — or the [ComfyUI-DMAD](https://github.com/Yzmblog/DMAD/tree/main/comfyui/ComfyUI-DMAD) sampler and sigma nodes. "12.5×" is the NFE count (50→4), not a measured speedup.*

*drbaph's `experimental/` folder holds two extract families: **VDN-H3 8-step extracts** from the [VDN-H3](#vdn-h3-video-deltanet) 8-step DMD stage (a full-layout FL2VA file that works on both FL2VA and Ref2VA, plus pruned variants, 2.12–2.13 GB) and a **TaoMate 3-step EMA** conversion of Alibaba's [TaoMate-H3](#taomate-h3) streaming adapter (2.31 GB; recommended 3- and 4-step sigma ladders in the repo).*

*[videorebirth/hyperflow](https://huggingface.co/videorebirth/hyperflow) is Video Rebirth's official **8-step flow self-distillation** for H3 — one file covering `t2va` / `fl2va` / `ref2va`. ⚠️ **Not a drop-in LoRA**: the file carries keys for a second time embedder that only exists once the [Video-Rebirth/hyperflow](https://github.com/Video-Rebirth/hyperflow) loader has installed it. drbaph's `…_comfyui_…` conversions take a manual 9-point sigma schedule, non-`pruned` files for the full base and `pruned` for the pruned/curve-form base. ⚠️ License: MiniMax H3 Community License with territorial limits — not licensed in the EU, UK, South Korea or the US without MiniMax's separate authorization.*

*HardGravy2's 6-step rank-64 merge combines lightx2v + larryvrh turbo LoRAs with JonXL's photorealism LoRA (merge formula unpublished). MiniMax H3 Community License.*

*[vladmandic/MiniMax-H3-Turbo-LoRA](https://huggingface.co/vladmandic/MiniMax-H3-Turbo-LoRA) is a **diffusers-format mirror collection** rather than a new training run — 11 renamed copies of the turbo LoRAs already listed above (lightx2v ×5, larryvrh ×3, silveroxides ×2, plus alibaba-pai's two PDD 8-step files), curated by the SD.Next author. Handy as one-stop `from_pretrained` downloads — the upstream repos remain the source of truth. Apache-2.0.*

*[maxsssssss/MiniMax-H3-PDD-LoRA](https://huggingface.co/maxsssssss/MiniMax-H3-PDD-LoRA) is an **independent PDD (Parallel Decoding Distillation)** student ([arXiv:2607.26004](https://arxiv.org/abs/2607.26004)) — same idea as alibaba-pai's Acc LoRAs above, different implementation and weights. A LoRA **plus MultiStepHeads video/audio output projections**. ⚠️ The weights carry the output heads, so **stock LoRA loaders will not work**: the `comfy/` files (1.32 GB each) run through the [ComfyUI-MiniMax-H3-PDD](https://github.com/lukas-9936/ComfyUI-MiniMax-H3-PDD) node pack's **H3 PDD Acceleration (8-Step)** node, while the root `pdd.safetensors` / `pdd_ema.safetensors` pair (2.56 GB each, EMA recommended) needs the author's [better_trainer](https://github.com/maxs-kan/better_trainer) scripts instead.*
*[aptech0081/MiniMax-H3-PDD-ComfyUI](https://huggingface.co/aptech0081/MiniMax-H3-PDD-ComfyUI) converts the official [alibaba-pai Acc LoRAs](https://huggingface.co/alibaba-pai/MiniMax-H3-Acc-LoRAs) into ComfyUI form — no retraining. The **with-heads** bakes carry the 32 video + 32 audio PDD heads and load in **native ComfyUI with PR #17157** (merged 2026-10-18) — no node pack; the **without-heads** bake and the two trunk LoRAs still need the [ComfyUI-MiniMax-H3-PDD-Acc](https://github.com/Jalen-Brunson/ComfyUI-MiniMax-H3-PDD-Acc) pack (`lora_strength = 0.0`, `head_strength = 1.0`). ⚠️ The without-heads file was renamed from `..._baked_int8_convrot.safetensors` — old links 404. MiniMax H3 Community License.*
*■ **PTD** — *Parametric Trajectory Distillation* ([arXiv:2610.11498](https://arxiv.org/abs/2610.11498)) trains one independent low-rank adapter per inference step, so an 8-hop checkpoint runs in 8 transformer evaluations. ⚠️ Two requirements: the **original, unpruned Ref2VA transformer** is the only valid base (pruned, Turbo, PDD and quantized bases are invalid), and **two node packs** are needed — [ComfyUI-PTD](https://github.com/vita-epfl/PTD-inference) cloned **and** `pip install -e` (its `ptd_comfy` imports a sibling `ptd` package), plus the bundled `ComfyUI-MiniMaxH3-PTD` pack. The standard PTD loader cannot read these checkpoints: it accepts 4 and 6 hops but expects per-hop deltas on the base output head, not on a PDD head bank. ⚠️ Winnougan's repo says "Quantized-ComfyUI" but the files are **BF16 rank-pruned**, not quantized.*

*silveroxides/MiniMax-H3_tests is a single-author experiment hub beyond the rows listed — Ref2V/FL2V revision ladders, multistep deltas, FastH3 preview mirrors, a Viggle-Animate INT8 ConvRot conversion (31.7 GB), **silverturbo v1 and v2** in four builds each (the v2 files add optimized attention config layers — no attention-backend patcher needed) and a genuine ComfyUI-key-layout DMAD 4-step port (1.82 GB); browse the [repo](https://huggingface.co/silveroxides/MiniMax-H3_tests).*


*■ **SMD** ([page](https://zjwfufu.github.io/SMD-Page/), [arXiv:2610.18472](https://arxiv.org/abs/2610.18472), [code](https://github.com/zjwfufu/SMD)) — on-policy distillation LoRAs (rank 128, alpha 128) for Ref2VA and T2VA at 4 / 8 steps, each in a ComfyUI-native build and a Diffusers PEFT original (`lora/adapter_model.safetensors`). Load at strength 1.0 with BasicGuider (no CFG) and the supplied ManualSigmas, video shift 12 / audio shift 3, final-interval scale 0.5. ⚠️ Do not stack H3 Lightning or Turbo LoRAs on top. ComfyUI builds need no custom nodes; the `download_models.py` installer pulls the Comfy-Org base files (compact profile ≈42 GB, bf16 profile ≈101 GB). Diffusers originals need Linux + Python 3.12 + two CUDA GPUs (FSDP2, ≈144 GB per workflow). MiniMax H3 Community License.*

#### Wuli-Art Turbo (4-step + 8-step, ComfyUI conversions)

ComfyUI repackaging of **Wuli-Art / Alibaba's MiniMax-H3 Turbo** few-step audio+video distillations by [sandpies](https://huggingface.co/sandpies/Wuli-MiniMax-H3-Turbo-ComfyUI) — nothing was retrained, and all credit for the weights goes to Wuli-Art, the Alibaba RTP-Compression Team and MiniMax. ⚠️ **CPU-verified only** — not yet validated with a GPU render. ⚠️ **Needs ComfyUI >= 0.38.0**; every file loads through stock nodes.

The two distillations are structurally different and are **not** interchangeable:

* **8-step — full transformers with the 8 timesteps baked into fixed per-step AdaLN tables.** Load as a diffusion model (no LoRA on top). ⚠️ **On-schedule only** — other step counts, shifts, schedulers or multi-stage samplers evaluate off those tables, and time-embedding LoRAs (DMAD, PDD-style turbo) do not fit — plain style/character LoRAs stack fine. Off-label for audio on Ref2VA-derived bases.*
* **4-step — an LoRA + a 4-step head bank**, which is why core ComfyUI can swap the head per step natively.*

| Variant | Steps | Precision | Size | Download |
| :--- | :---: | :--- | :---: | :--- |
| `4step trunk` (rank 128 LoRA, any base) | 4 | ![bf16][badge-bf16] | 1.96 GB | [![][gh-sandpies]](https://huggingface.co/sandpies/Wuli-MiniMax-H3-Turbo-ComfyUI/resolve/main/4step/wuli_h3_turbo_4step_v1_trunk_comfyui_bf16.safetensors) |
| `4step full · FL2VA` (LoRA + head bank in one file) | 4 | ![bf16][badge-bf16] | 1.97 GB | [![][gh-sandpies]](https://huggingface.co/sandpies/Wuli-MiniMax-H3-Turbo-ComfyUI/resolve/main/4step/wuli_h3_turbo_4step_v1_full_fl2varel_comfyui.safetensors) |
| `8step · int8 ConvRot` (recommended of the plain 8-step) | 8 | ![int8][badge-int8] | 21.4 GB | [![][gh-sandpies]](https://huggingface.co/sandpies/Wuli-MiniMax-H3-Turbo-ComfyUI/resolve/main/8step/wuli_h3_turbo_8step_v1_comfyui_int8_convrot.safetensors) |
| `8step · bf16` (full precision) | 8 | ![bf16][badge-bf16] | 40.6 GB | [![][gh-sandpies]](https://huggingface.co/sandpies/Wuli-MiniMax-H3-Turbo-ComfyUI/resolve/main/8step/wuli_h3_turbo_8step_v1_comfyui_bf16.safetensors) |
| `8step unlocked × FlashGen 0.5` (works well as-is) | 8 | ![int8][badge-int8] | 25.0 GB | [![][gh-sandpies]](https://huggingface.co/sandpies/Wuli-MiniMax-H3-Turbo-ComfyUI/resolve/main/8step-unlocked-flashgen/wuli_h3_turbo_8step_v1_unlocked_flashgen050_comfyui_int8_convrot_hq.safetensors) |

*■ **The `unlocked` files are the practical ones.** The same transformer with only the time-embedding tensors smoothed, so **6–12 steps and any scheduler/sampler work** (`simple`, `beta`, `sgm_uniform` · euler, `dpmpp_2m`, `res_multistep` · CFG 1). Far from 8 steps (4–5 or 16+, or `karras`/`exponential`, which pile steps at very low noise) the trunk was not built for it and may soften or overcook. The `..._int8_convrot_hq` builds (25.0 GB) need ~24 GB VRAM.*

*■ **`8step-hybrid/` — one model for both text-to-video and reference-to-video.** FL2VA unlocked + FlashGen 0.5 merge with the per-block AdaLN of **blocks 25–49 swapped for Ref2VA's** (hard cut, smhfacct's FL2VA-base hybrid method). Three builds: plain, **Realism-People 1.0 baked in** (trigger `r34l1sm`), and **Kijai's Ref2VA reference LoRA 1.0 baked in**. ⚠️ Do not also load the baked-in LoRAs.

* **8-step Ref2VA** (`8step-ref2va/`, `8step-ref2va-unlocked/`) is a **weight-space merge** (`Ref2VA + (Wuli 8-step − FL2VA)`), not a Wuli training run. ⚠️ **Untested in generation** (CPU-verified weights only). Use the Ref2VA conditioning nodes.*
* **The rank-256 LoRA extract** (`8step/..._lora_r256_comfyui`, 2.57 GB) is **approximate** — it captures only about half of the update; use it to move your own base part-way toward 8-step, not as a substitute for the checkpoint.*
* **4-step settings: `shift_video 6 / shift_audio 3`** — the 12/3 default is wrong for the 4-step. 8-step keeps 12/3.
* The repo was renamed (`...-Turbo-4step-ComfyUI` redirects here) and the 8-step files moved out of a separate repo, so older links to `Wuli-MiniMax-H3-Turbo-8step-ComfyUI` are stale.

#### Mini Turbo Experiments (PotatoForge)

SVD-truncated copies of existing turbo LoRAs (lightx2v, TaoMate, DMAD, silveroxides Dareties, Pika Flex) by [PotatoForge](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments) — 9–101 MB instead of 1–4 GB. ⚠️ Barely tested; not retrained. MiniMax H3 Community License (excludes EU/UK/KR/US).

| Variant | Steps | Precision | Size | Download |
| :--- | :---: | :--- | :---: | :--- |
| `lightx2v fl2v 4-step v1.3 · r1 per-qkv` | 4 | ![bf16][badge-bf16] | 14.6 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_4step_v1.3/minimax_h3_fl2v_turbo_4step_v1.3_768p_comfyui_bf16_rank1_per_qkv_bf16.safetensors) |
| `lightx2v fl2v 4-step v1.3 · r1` | 4 | ![bf16][badge-bf16] | 9.3 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_4step_v1.3/minimax_h3_fl2v_turbo_4step_v1.3_768p_comfyui_bf16_rank1_bf16.safetensors) |
| `lightx2v fl2v 4-step v1.3 · r4` | 4 | ![bf16][badge-bf16] | 37.0 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_4step_v1.3/minimax_h3_fl2v_turbo_4step_v1.3_768p_comfyui_bf16_rank4_bf16.safetensors) |
| `lightx2v fl2v 4-step v1.1 · r1 per-qkv` | 4 | ![bf16][badge-bf16] | 14.6 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_4step_v1.1/minimax_h3_fl2v_turbo_4step_v1.1_768p_comfyui_bf16_rank1_per_qkv_bf16.safetensors) |
| `lightx2v fl2v 4-step v1.1 · r4` | 4 | ![bf16][badge-bf16] | 37.0 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_4step_v1.1/minimax_h3_fl2v_turbo_4step_v1.1_768p_comfyui_bf16_rank4_bf16.safetensors) |
| `lightx2v fl2v 8-step v1.2 · r1 per-qkv` | 8 | ![bf16][badge-bf16] | 24.2 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_8step_v1.2/minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16_rank1_per_qkv_bf16.safetensors) |
| `lightx2v fl2v 8-step v1.2 · r4` | 8 | ![bf16][badge-bf16] | 75.1 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_fl2v_8step_v1.2/minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16_rank4_bf16.safetensors) |
| `lightx2v ref2v 8-step v1.1 · r1 per-qkv` | 8 | ![bf16][badge-bf16] | 14.6 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_ref2v_8step_v1.1/minimax_h3_ref2v_turbo_8step_v1.1_768p_comfyui_bf16_rank1_per_qkv_bf16.safetensors) |
| `lightx2v ref2v 8-step v1.1 · r4` | 8 | ![bf16][badge-bf16] | 37.0 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/lightx2v_ref2v_8step_v1.1/minimax_h3_ref2v_turbo_8step_v1.1_768p_comfyui_bf16_rank4_bf16.safetensors) |
| `TaoMate FL2VA 3-step · r4` | 3 | ![bf16][badge-bf16] | 37.0 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/taomate_fl2va_3step/TaoMate-H3-FL2VA-3Step-ComfyUI-BF16_rank4_bf16.safetensors) |
| `DMAD 4-step full-critic · r4 per-qkv` | 4 | ![bf16][badge-bf16] | 58.4 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/dmad_4step_full_critic/dmad_minimax_h3_4step_full_critic_comfyui_rank4_per_qkv_bf16.safetensors) |
| `DMAD 8-step full-critic · r4 per-qkv` | 8 | ![bf16][badge-bf16] | 58.4 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/dmad_8step_full_critic/dmad_minimax_h3_8step_full_critic_comfyui_rank4_per_qkv_bf16.safetensors) |
| `Silver Dareties 4→8-step · r1 per-qkv` | 4→8 | ![bf16][badge-bf16] | 24.2 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/silver_dareties_4to8step/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_rank1_per_qkv_bf16.safetensors) |
| `Silver Dareties 4→8-step · r4` | 4→8 | ![bf16][badge-bf16] | 75.1 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/silver_dareties_4to8step/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_rank4_bf16.safetensors) |
| `Silver Dareties 4→8-step · r4 per-qkv` | 4→8 | ![bf16][badge-bf16] | 96.4 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/silver_dareties_4to8step/minimax_h3_fl2v_lightx2v_turbo_4to8step_v0.1-v1.0_768p_v4_step600_dareties_rank4_per_qkv_bf16.safetensors) |
| `Pika Flex Turbo 8-step HD · r4` | 8 | ![bf16][badge-bf16] | 37.0 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/pika_flex_8step_hd/pika_h3_flex_turbo_8step_hd_fl2va_rank4_bf16.safetensors) |
| `Pika Flex Turbo 8-step HD · r4 per-qkv` | 8 | ![bf16][badge-bf16] | 58.4 MB | [![][gh-PotatoForge]](https://huggingface.co/PotatoForge/minimax-h3-mini-loras-experiments/resolve/main/minimax_h3_lowrank/pika_flex_8step_hd/pika_h3_flex_turbo_8step_hd_fl2va_rank4_per_qkv_bf16.safetensors) |

<p id="quants" align="center">══════════════════════════════════</p>

### ▣ Quantized Models

Unified quantization tables for FL2VA and Ref2VA. The **Pruned** column marks whether the checkpoint is AdaLN-pruned (smaller, ComfyUI-only). The **Method** column identifies the quantization scheme. Multiple sources for the same quant are separated by `┊`.

**Key:** ConvRot = ConvRotation INT8/INT4 quantization · Lean = selective BF16 island retention · DT-sQKV = Dynamic-Time separate-QKV (patch required) · W4A8 = 4-bit weight / 8-bit activation · GGUF = llama.cpp GGUF format · NF4 = bitsandbytes 4-bit · OrbitQuant = native W4A4 packed path · Hybrid = partial NVFP4 layers on Blackwell.

*Items marked ⚠️ require a [ComfyUI core patch](https://huggingface.co/DmitryDB/MiniMax-H3-DynTime-sQKV) — they do not load in unmodified ComfyUI.*

<details>
<summary><b>FL2VA — Unified Quantization Table</b></summary>

| Pruned | Precision | Method | Size | Download |
| :---: | :---: | :--- | :---: | :--- |
| | ![bf16][badge-bf16] | BF16 | 61.73 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_bf16.safetensors) |
| | ![bf16][badge-bf16] | Hybrid (fl2va base + ref2va adaln b15-49) | 20.97 GB | [![][gh-smhfacct]](https://huggingface.co/smhfacct/Minimax-H3-fl2va-ref2va-hybrid-models/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b15-49.safetensors) |
| | ![bf16][badge-bf16] | Hybrid (fl2va base + ref2va adaln b20-49) | 20.97 GB | [![][gh-smhfacct]](https://huggingface.co/smhfacct/Minimax-H3-fl2va-ref2va-hybrid-models/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b20-49.safetensors) |
| | ![bf16][badge-bf16] | Hybrid (fl2va base + ref2va adaln b25-49) | 20.97 GB | [![][gh-smhfacct]](https://huggingface.co/smhfacct/Minimax-H3-fl2va-ref2va-hybrid-models/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b25-49.safetensors) |
| | ![bf16][badge-bf16] | Hybrid (fl2va base + ref2va adaln b30-49) | 20.97 GB | [![][gh-smhfacct]](https://huggingface.co/smhfacct/Minimax-H3-fl2va-ref2va-hybrid-models/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b30-49.safetensors) |
| | ![fp8][badge-fp8] | Hybrid (fl2va base + ref2va adaln b15-49) | 19.52 GB | [![][gh-xtanqn]](https://huggingface.co/xtanqn/MiniMax-H3-fl2va-ref2va-b25-49-r1024-r0/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b15-49-fp8_scaled.safetensors) |
| | ![fp8][badge-fp8] | Hybrid (fl2va base + ref2va adaln b20-49) | 19.52 GB | [![][gh-xtanqn]](https://huggingface.co/xtanqn/MiniMax-H3-fl2va-ref2va-b25-49-r1024-r0/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b20-49-fp8_scaled.safetensors) |
| | ![fp8][badge-fp8] | Hybrid (fl2va base + ref2va adaln b25-49) | 19.52 GB | [![][gh-xtanqn]](https://huggingface.co/xtanqn/MiniMax-H3-fl2va-ref2va-b25-49-r1024-r0/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b25-49-fp8_scaled.safetensors) |
| | ![fp8][badge-fp8] | Hybrid (fl2va base + ref2va adaln b30-49) | 19.52 GB | [![][gh-xtanqn]](https://huggingface.co/xtanqn/MiniMax-H3-fl2va-ref2va-b25-49-r1024-r0/resolve/main/minimax_h3_hybrid_fl2va_ref2va_b30-49-fp8_scaled.safetensors) |
| | ![fp8][badge-fp8] | Delta-Fused r1024 (trunk rank-1024 + adaln full from ref2va) | 19.52 GB | [![][gh-xtanqn]](https://huggingface.co/xtanqn/MiniMax-H3-fl2va-ref2va-b25-49-r1024-r0/resolve/main/minimax_h3_delta_fl2va_ref2va_r1024_fp8_scaled.safetensors) |
| | ![fp8][badge-fp8] | Delta-Fused r0 (full-rank ≈ ref2va fp8) | 19.52 GB | [![][gh-xtanqn]](https://huggingface.co/xtanqn/MiniMax-H3-fl2va-ref2va-b25-49-r1024-r0/resolve/main/minimax_h3_delta_fl2va_ref2va_r0_fp8_scaled.safetensors) |
| | ![int8][badge-int8] | ConvRot | 31.70 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors) |
| | ![fp8][badge-fp8] | FP8 E4M3FN | 43.78 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax_h3_fl2va_fp8_e4m3fn/resolve/main/minimax_h3_fl2va_fp8_e4m3fn.safetensors) |
| | ![mxfp8][badge-mxfp8] | MXFP8 | 44.34 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax_h3_fl2va_fp8_e4m3fn/resolve/main/minimax_h3_fl2va_mxfp8.safetensors) |
| | ![mxfp8][badge-mxfp8] | ⚠️ MXFP8 (vLLM-Omni; AdaLN kept BF16) | 43.65 GB | [![][gh-intel-ai]](https://huggingface.co/intel-ai/MiniMax-H3-MXFP8-CT-AutoRound/resolve/main/FL2VA/transformer/model-00001-of-00011.safetensors) |
| | ![fp8][badge-fp8] | FP8 + FP16 attn | 26.70 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax_h3_fl2va_fp8_e4m3fn/resolve/main/minimax_h3_fl2va_fp16attn_fp8.safetensors) |
| | ![int8][badge-int8] | ConvRot Lean | 21.91 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/FL2VA/MiniMax-H3_FL2VA-INT8-ConvRot-HQ.safetensors) |
| | ![int8][badge-int8] | ConvRot | 20.94 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/FL2VA/MiniMax-H3_FL2VA-INT8-ConvRot.safetensors) |
| | ![int8][badge-int8] | ConvRot Lite | 20.33 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/FL2VA/MiniMax-H3_FL2VA-INT8-ConvRot-Lite.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 13.60 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/FL2VA/MiniMax-H3_FL2VA-NVFP4-HQ.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 10.86 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/FL2VA/MiniMax-H3_FL2VA-NVFP4.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 32.05 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_fl2va_nvfp4.safetensors) |
| | ![int4][badge-int4] | NF4 | 15.98 GB | [![][gh-DiffSynth-Studio]](https://huggingface.co/DiffSynth-Studio/MiniMax-H3-NF4/resolve/main/minimax-h3-fl2va-nf4.safetensors) |
| | | OrbitQuant W4A4 | 17.03 GB | [![][gh-WaveCut]](https://huggingface.co/WaveCut/MiniMax-H3-OrbitQuant-W4A4/resolve/main/transformer/diffusion_pytorch_model-00001-of-00005.safetensors) |
| | ![int8][badge-int8] | ⚠️ DT-sQKV ConvRot | 21.00 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-DynTime-sQKV/resolve/main/FL2VA/MiniMax-H3_FL2VA-DT-sQKV-INT8-ConvRot.safetensors) |
| | ![int8][badge-int8] | ⚠️ DT-sQKV ConvRot Lean | 27.99 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-DynTime-sQKV/resolve/main/FL2VA/MiniMax-H3_FL2VA-DT-sQKV-INT8-ConvRot-HQ.safetensors) |
| ✓ | ![bf16][badge-bf16] | BF16 | 37.46 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_bf16.safetensors) |
| ✓ | ![fp8][badge-fp8] | FP8 scaled | 19.52 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_fp8_scaled.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot | 19.53 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) ┊ [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_FL2VA_pruned_int8_convrot.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot · ⚠️ PDMD 4-step baked in | 19.53 GB | [![][gh-Spectrallic]](https://huggingface.co/Spectrallic/MiniMax-H3-PDMD-4step-int8-convrot/resolve/main/minimax_h3_fl2va_pruned_pdmd_4step_int8_convrot.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot · no token_refiner | 18.09 GB | [![][gh-isichan--ai]](https://huggingface.co/isichan-ai/MiniMax-H3-FL2VA-norefiner/resolve/main/minimax_h3_fl2va_norefiner.safetensors) |
| ✓ | ![nvfp4][badge-nvfp4] | NVFP4 | 18.69 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_fl2va_pruned_nvfp4.safetensors) |
| ✓ | ![nvfp4][badge-nvfp4] | NVFP4 + ConvRot INT8 | 18.69 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_fl2va_pruned_nvfp4_convrot_int8.safetensors) |
| ✓ | ![nvfp4][badge-nvfp4] | NVFP4 | 11.67 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_FL2VA_pruned_nvfp4.safetensors) ┊ [![][gh-coolthor]](https://huggingface.co/coolthor/MiniMax-H3-pruned-NVFP4/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_nvfp4.safetensors) |
| ✓ | ![int4][badge-int4] | Mixed INT4/INT8 ConvRot | 14.81 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_FL2VA_pruned_mixed_int4_int8_convrot.safetensors) ┊ [![][gh-tsolful]](https://huggingface.co/tsolful/Minimax_H3_INT4MixedConvRot/resolve/main/minimax_h3_fl2va_pruned_INT4BQ.safetensors) |
| ✓ | ![int4][badge-int4] | Mixed INT4/INT8 ConvRot Lean | 17.27 GB | [![][gh-tsolful]](https://huggingface.co/tsolful/Minimax_H3_INT4MixedConvRot/resolve/main/minimax_h3_fl2va_pruned_INT4Q.safetensors) |
| ✓ | ![int4][badge-int4] | INT4 ConvRot | 15.67 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_fl2va_pruned_int4_convrot_simple.safetensors) |
| ✓ | ![int4][badge-int4] | Mixed INT4/INT8 ConvRot | 18.92 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_fl2va_pruned_mixed_int4_int8_convrot_simple.safetensors) |
| ✓ | ![int4][badge-int4] | W4A8 ConvRot | 11.68 GB | [![][gh-AX1Y2JP]](https://huggingface.co/AX1Y2JP/MiniMax-H3-W4A8-ConvRot/resolve/main/minimax_h3_fl2va_pruned_symw4a8convrot.safetensors) ┊ [![][gh-Kijai]](https://huggingface.co/Kijai/MiniMax-H3-experimental/resolve/main/minimax_h3_fl2va_pruned_w4a8_mixed.safetensors) ┊ [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-INT4_Convrot_ComfyUI/resolve/main/minimax_h3_fl2va_pruned-w4a8_convrot_pruned.safetensors) |
| ✓ | ![int8][badge-int8] | ⚠️ INT8 (diffusers + torchao) | 18.86 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-FP8/resolve/main/MiniMax-H3-INT8.safetensors) |
| ✓ | ![int8][badge-int8] | ⚠️ INT8 ConvRot (diffusers + torchao) | 18.86 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-FP8/resolve/main/MiniMax-H3-INT8-ConvRot.safetensors) |
| ✓ | ![fp8][badge-fp8] | ⚠️ FP8 (diffusers + torchao) | 18.87 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-FP8/resolve/main/MiniMax-H3-FP8.safetensors) |
| | ![fp8][badge-fp8] | FP8 E4M3 (diffusers layout, BF16 edges) | 31.69 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_4step_v1.1_768p_fp8.safetensors) |

*GGUF quants — see [GGUF section](#gguf) below.*

*`no token_refiner` is a surgical derivative of Comfy-Org's pruned INT8 ConvRot FL2VA: [isichan-ai](https://huggingface.co/isichan-ai/MiniMax-H3-FL2VA-norefiner) deletes the 16 `token_refiner.blocks.*` tensors (1.44 GiB) and keeps `final_norm`, so the file simply loads in `UNETLoader` where the original went — same seed and prompt showed no visible quality change (not bit-identical), and it raises the author's resolution ceiling from 1.2 MP to 1.4 MP on a 32 GB RTX 5090. Everything else is byte-identical to the Comfy-Org file.*

*■ **intel-ai MXFP8** ([repo](https://huggingface.co/intel-ai/MiniMax-H3-MXFP8-CT-AutoRound), MiniMax H3 Community License) is Intel auto-round's quant of **both** DiTs **and** the Qwen3-VL text encoder (see [Text Encoders](#text-encoder)): the 312 main-block linears go to F8_E4M3 with U8 E8M0 block scales (group 32, symmetric), while the ≈13 B-parameter **AdaLN branch stays BF16**. Each DiT drops from ~62 GB (bf16) to **43.65 GB (−29%)**; the text encoder 63 → 34 GB (−46%). Target stack is vLLM-Omni on 2×H200 (TP2), where the FP8 weights run through a Marlin **dequant** kernel — correct and memory-saving, **not** faster. Quality on the card's own seed-matched reproduction of the official T2VA showcase: VBench dense93 `imaging_quality` **0.6284 vs 0.6306** bf16 (−0.35%). Diffusers-format repo — **not a ComfyUI single-file**; the link above is shard 1 of 11.*

*■ **lightx2v FP8 full transformer** (`minimax_h3_fl2v_turbo_4step_v1.1_768p_fp8.safetensors`, 31.69 GB) is not a LoRA: it is a full FP8 (94.9% F8_E4M3, BF16 edges) diffusers-layout transformer (`transformer_blocks.*`, `proj_in/out`). ⚠️ Stock ComfyUI does **not** detect it as MiniMax H3 (no `video_patch_proj`/`audio_patch_proj`, and no H3 diffusers→ComfyUI key map exists) — it needs the diffusers / LightX2V stack. Undocumented upstream (the card only advertises the online LightX2V Studio app). MiniMax H3 Community License.*

</details>

<details>
<summary><b>Ref2VA — Unified Quantization Table</b></summary>

| Pruned | Precision | Method | Size | Download |
| :---: | :---: | :--- | :---: | :--- |
| | ![bf16][badge-bf16] | BF16 | 61.73 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_bf16.safetensors) |
| | ![int8][badge-int8] | ConvRot | 31.70 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors) ┊ [![][gh-t8star]](https://huggingface.co/t8star/minimax_h3_ref2va_patchin_hf102/resolve/main/minimax_h3_ref2va_patchin_hf102_T8.safetensors) |
| | ![int8][badge-int8] | ConvRot Lean | 21.91 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-INT8-ConvRot-HQ.safetensors) |
| | ![int8][badge-int8] | ConvRot | 20.94 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-INT8-ConvRot.safetensors) |
| | ![int8][badge-int8] | ConvRot Lite | 20.33 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-INT8-ConvRot-Lite.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 13.60 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-NVFP4-HQ.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 10.86 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-ComfyUI-Quants/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-NVFP4.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 32.05 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_ref2va_nvfp4.safetensors) |
| | ![nvfp4][badge-nvfp4] | NVFP4 | 22.76 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_Ref2VA_nvfp4_mixed.safetensors) |
| | ![int4][badge-int4] | NF4 | 15.98 GB | [![][gh-DiffSynth-Studio]](https://huggingface.co/DiffSynth-Studio/MiniMax-H3-NF4/resolve/main/minimax-h3-ref2va-nf4.safetensors) |
| | ![mxfp8][badge-mxfp8] | ⚠️ MXFP8 (vLLM-Omni; AdaLN kept BF16) | 43.65 GB | [![][gh-intel-ai]](https://huggingface.co/intel-ai/MiniMax-H3-MXFP8-CT-AutoRound/resolve/main/Ref2VA/transformer/model-00001-of-00011.safetensors) |
| | | OrbitQuant W4A4 | 17.03 GB | [![][gh-WaveCut]](https://huggingface.co/WaveCut/MiniMax-H3-OrbitQuant-W4A4/resolve/main/transformer_ref/diffusion_pytorch_model-00001-of-00005.safetensors) |
| | ![nvfp4][badge-nvfp4] | Hybrid NVFP4 (FFN-only) | 16.38 GB | [![][gh-abakanai]](https://huggingface.co/abakanai/Minimax_h3_hybrid/resolve/main/minimax_h3_ref2va_pruned_hybrid_ffn_nvfp4_blackwell.safetensors) |
| | ![nvfp4][badge-nvfp4] | Hybrid NVFP4 (QKV+FFN) | 14.03 GB | [![][gh-abakanai]](https://huggingface.co/abakanai/Minimax_h3_hybrid/resolve/main/minimax_h3_ref2va_pruned_hybrid_nvfp4_blackwell.safetensors) |
| | ![int8][badge-int8] | ⚠️ DT-sQKV ConvRot | 21.00 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-DynTime-sQKV/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-DT-sQKV-INT8-ConvRot.safetensors) |
| | ![int8][badge-int8] | ⚠️ DT-sQKV ConvRot Lean | 27.99 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-DynTime-sQKV/resolve/main/Ref2VA/MiniMax-H3_Ref2VA-DT-sQKV-INT8-ConvRot-HQ.safetensors) |
| ✓ | ![bf16][badge-bf16] | BF16 | 37.46 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_bf16.safetensors) |
| ✓ | ![fp8][badge-fp8] | FP8 scaled | 19.52 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_fp8_scaled.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot | 19.53 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) ┊ [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_Ref2VA_pruned_int8_convrot.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot · ⚠️ PDMD 4-step baked in | 19.53 GB | [![][gh-Spectrallic]](https://huggingface.co/Spectrallic/MiniMax-H3-PDMD-4step-int8-convrot/resolve/main/minimax_h3_ref2va_pruned_pdmd_4step_int8_convrot.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot · ⚠️ PDD 8-step Acc LoRA baked in | 19.5 GB · 19.6 GB | [![][gh-Asirus]](https://huggingface.co/Asirus/minimax_h3_ref2va_pdd_baked_int8_convrot/resolve/main/minimax_h3_ref2va_pdd_baked_int8_convrot.safetensors) ┊ [![][gh-Asirus]](https://huggingface.co/Asirus/minimax_h3_ref2va_pdd_baked_int8_convrot/resolve/main/minimax_h3_ref2va_pdd_baked_int8_convrot_embedded_heads.safetensors) |
| ✓ | ![int8][badge-int8] | ConvRot · ⚠️ TaoMate 8-step adapter baked in · gated (manual) | 19.53 GB | [![][gh-Asirus]](https://huggingface.co/Asirus/minimax_h3_ref2va_pruned_int8_convrot_taomate_8_step/resolve/main/minimax_h3_ref2va_pruned_int8_convrot_taomate_0p9.safetensors) ┊ [![][gh-Asirus]](https://huggingface.co/Asirus/minimax_h3_ref2va_pruned_int8_convrot_taomate_8_step/resolve/main/minimax_h3_ref2va_pruned_int8_convrot_taomate_8_step.safetensors) |
| ✓ | ![nvfp4][badge-nvfp4] | NVFP4 | 18.69 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_ref2va_pruned_nvfp4.safetensors) |
| ✓ | ![nvfp4][badge-nvfp4] | NVFP4 + ConvRot INT8 | 18.69 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_ref2va_pruned_nvfp4_convrot_int8.safetensors) |
| ✓ | ![nvfp4][badge-nvfp4] | NVFP4 | 11.67 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_Ref2VA_pruned_nvfp4.safetensors) ┊ [![][gh-coolthor]](https://huggingface.co/coolthor/MiniMax-H3-pruned-NVFP4/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_nvfp4.safetensors) |
| ✓ | ![int4][badge-int4] | Mixed INT4/INT8 ConvRot | 14.06 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/resolve/main/MiniMax_H3_Ref2VA_pruned_mixed_int4_int8_convrot.safetensors) ┊ [![][gh-tsolful]](https://huggingface.co/tsolful/Minimax_H3_INT4MixedConvRot/resolve/main/minimax_h3_ref2va_pruned_INT4BQ.safetensors) |
| ✓ | ![int4][badge-int4] | Mixed INT4/INT8 ConvRot Lean | 17.18 GB | [![][gh-tsolful]](https://huggingface.co/tsolful/Minimax_H3_INT4MixedConvRot/resolve/main/minimax_h3_ref2va_pruned_INT4Q.safetensors) |
| ✓ | ![int4][badge-int4] | INT4 ConvRot | 15.67 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/minimax-h3-nvfp4/resolve/main/minimax_h3_ref2va_pruned_int4_convrot_simple.safetensors) |
| ✓ | ![int4][badge-int4] | W4A8 ConvRot | 11.68 GB | [![][gh-AX1Y2JP]](https://huggingface.co/AX1Y2JP/MiniMax-H3-W4A8-ConvRot/resolve/main/minimax_h3_ref2va_pruned_symw4a8convrot.safetensors) ┊ [![][gh-Kijai]](https://huggingface.co/Kijai/MiniMax-H3-experimental/resolve/main/minimax_h3_ref2va_pruned_w4a8_mixed.safetensors) ┊ [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-INT4_Convrot_ComfyUI/resolve/main/minimax_h3_ref2va_pruned-w4a8_convrot_pruned.safetensors) |
| ✓ | ![int8][badge-int8] | ⚠️ INT8 ConvRot (diffusers + torchao) | 18.86 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-FP8/resolve/main/MiniMax-H3-Ref2VA-INT8-ConvRot.safetensors) |
| ✓ | ![fp8][badge-fp8] | ⚠️ FP8 (diffusers + torchao) | 18.87 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-FP8/resolve/main/MiniMax-H3-Ref2VA-FP8.safetensors) |

*⚠️ **Asirus TaoMate-baked Ref2VA** ([repo](https://huggingface.co/Asirus/minimax_h3_ref2va_pruned_int8_convrot_taomate_8_step), gated — manual access approval, so download links 401 until approved): two files, `taomate_0p9` and `taomate_8_step`, both 19.53 GB — the same footprint as the stock Comfy-Org pruned INT8 ConvRot Ref2VA row above, re-exported with Alibaba's TaoMate streaming adapter **already baked in**, so no separate adapter load is needed. Same family as the author's PDD-baked row; pick by the adapter you want baked in.*

*GGUF quants — see [GGUF section](#gguf) below.*

</details>

<p id="gguf" align="center">· · · · · · · · · · · · · ·</p>

#### GGUF Quantized Models

GGUF quants for use with stable-diffusion.cpp, ComfyUI, and Unsloth. Non-pruned sources: [Abiray/MiniMax-H3-GGUF](https://huggingface.co/Abiray/MiniMax-H3-GGUF), [vantagewithai/MiniMax-H3-comfyUI-GGUF](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF), [realrebelai/MiniMax-H3_GGUFs](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs). Pruned sources: [unsloth/MiniMax-H3-GGUF](https://huggingface.co/unsloth/MiniMax-H3-GGUF), [MarxistLeninist/MiniMax-H3-FL2VA-Pruned-IQ1-GGUF](https://huggingface.co/MarxistLeninist/MiniMax-H3-FL2VA-Pruned-IQ1-GGUF).

<details>
<summary><b>FL2VA GGUF</b></summary>

| Pruned | Quant | Size | Download |
| :---: | :---: | :---: | :--- |
| | ![Q2_K][badge-Q2_K] | 17.42 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs/resolve/main/MiniMax-H3-FL2VA-Q2_K-(Mixed_Precision).gguf) |
| | ![Q3_K_M][badge-Q3_K_M] | 14.50 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q3_K_M.gguf) ┊ [![][gh-realrebelai]](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs/resolve/main/MiniMax-H3-FL2VA-Q3_K_M.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q3_K_M.gguf) |
| |![Q3_K_S][badge-Q3_K_S] | 14.50 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q3_K_S.gguf) |
| | ![Q4_0][badge-Q4_0] | 17.36 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q4_0.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q4_0.gguf) |
| | ![Q4_1][badge-Q4_1] | 20.41 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q4_1.gguf) |
| | ![Q4_K_M][badge-Q4_K_M] | 18.50 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q4_K_M.gguf) ┊ [![][gh-realrebelai]](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs/resolve/main/MiniMax-H3-FL2VA-Q4_K_M.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q4_K_M.gguf) |
| | ![Q4_K_S][badge-Q4_K_S] | 18.49 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q4_K_S.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q4_K_S.gguf) |
| | ![Q5_0][badge-Q5_0] | 21.21 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q5_0.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q5_0.gguf) |
| | ![Q5_1][badge-Q5_1] | 24.17 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q5_1.gguf) |
| | ![Q5_K_M][badge-Q5_K_M] | 22.25 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q5_K_M.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q5_K_M.gguf) |
| | ![Q5_K_S][badge-Q5_K_S] | 22.25 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q5_K_S.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q5_K_S.gguf) |
| | ![Q6_K][badge-Q6_K] | 26.28 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q6_K.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q6_K.gguf) |
| | ![Q8_0][badge-Q8_0] | 33.56 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-FL2VA-Q8_0.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/fl2va/minimax_h3_fl2va-Q8_0.gguf) |
| ✓ | ![Q2_K][badge-Q2_K] | 6.26 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-Q2_K.gguf) |
| ✓ | ![Q3_K_M][badge-Q3_K_M] | 8.16 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-Q3_K.gguf) |
| ✓ | ![Q4_K_M][badge-Q4_K_M] | 10.64 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-Q4_K.gguf) |
| ✓ | ![Q5_0][badge-Q5_0] | 12.97 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-Q5_0.gguf) |
| ✓ | ![Q6_K][badge-Q6_K] | 15.45 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-Q6_K.gguf) |
| ✓ | ![Q8_0][badge-Q8_0] | 19.97 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-Q8_0.gguf) |
| ✓ | ![UD-Q2_K_XL][badge-UD-Q2_K_XL] | 7.51 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-UD-Q2_K_XL.gguf) |
| ✓ | ![UD-Q3_K_XL][badge-UD-Q3_K_XL] | 8.90 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_fl2va_pruned-UD-Q3_K_XL.gguf) |
| ✓ | ![IQ1_S][badge-IQ1_S] | 3.78 GB | [![][gh-MarxistLeninist]](https://huggingface.co/MarxistLeninist/MiniMax-H3-FL2VA-Pruned-IQ1-GGUF/resolve/main/minimax_h3_fl2va_pruned-IQ1_S.gguf) |
| ✓ | ![IQ1_M][badge-IQ1_M] | 4.22 GB | [![][gh-MarxistLeninist]](https://huggingface.co/MarxistLeninist/MiniMax-H3-FL2VA-Pruned-IQ1-GGUF/resolve/main/minimax_h3_fl2va_pruned-IQ1_M.gguf) |

</details>

<details>
<summary><b>Ref2VA GGUF</b></summary>

| Pruned | Quant | Size | Download |
| :---: | :---: | :---: | :--- |
| | ![Q3_K_M][badge-Q3_K_M] | 14.50 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q3_K_M.gguf) ┊ [![][gh-realrebelai]](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs/resolve/main/MiniMax-H3-REF2VA-Q3_K_M.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q3_K_M.gguf) |
| | ![Q3_K_S][badge-Q3_K_S] | 14.50 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q3_K_S.gguf) |
| | ![Q4_0][badge-Q4_0] | 17.36 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q4_0.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q4_0.gguf) |
| | ![Q4_1][badge-Q4_1] | 20.41 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q4_1.gguf) |
| | ![Q4_K_M][badge-Q4_K_M] | 18.49 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q4_K_M.gguf) ┊ [![][gh-realrebelai]](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs/resolve/main/MiniMax-H3-REF2VA-Q4_K_M.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q4_K_M.gguf) |
| | ![Q4_K_S][badge-Q4_K_S] | 18.49 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q4_K_S.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q4_K_S.gguf) |
| | ![Q5_0][badge-Q5_0] | 21.21 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q5_0.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q5_0.gguf) |
| | ![Q5_1][badge-Q5_1] | 24.17 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q5_1.gguf) |
| | ![Q5_K_M][badge-Q5_K_M] | 22.25 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q5_K_M.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q5_K_M.gguf) |
| | ![Q5_K_S][badge-Q5_K_S] | 22.25 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q5_K_S.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q5_K_S.gguf) |
| | ![Q6_K][badge-Q6_K] | 26.28 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q6_K.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q6_K.gguf) |
| | ![Q8_0][badge-Q8_0] | 33.56 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/unet/MiniMax-H3-Ref2VA-Q8_0.gguf) ┊ [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/MiniMax-H3-comfyUI-GGUF/resolve/main/ref2va/minimax_h3_ref2va-Q8_0.gguf) |
| ✓ | ![Q2_K][badge-Q2_K] | 6.22 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_ref2va_pruned-Q2_K.gguf) |
| ✓ | ![Q3_K_M][badge-Q3_K_M] | 8.12 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_ref2va_pruned-Q3_K.gguf) |
| ✓ | ![Q4_K_M][badge-Q4_K_M] | 10.60 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_ref2va_pruned-Q4_K.gguf) |
| ✓ | ![Q5_0][badge-Q5_0] | 12.94 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_ref2va_pruned-Q5_0.gguf) |
| ✓ | ![Q6_K][badge-Q6_K] | 15.42 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_ref2va_pruned-Q6_K.gguf) |
| ✓ | ![Q8_0][badge-Q8_0] | 19.94 GB | [![][gh-unsloth]](https://huggingface.co/unsloth/MiniMax-H3-GGUF/resolve/main/minimax_h3_ref2va_pruned-Q8_0.gguf) |
| ✓ | ![Q4_0][badge-Q4_0] | 10.8 GB | [![][gh-AbrahamPJ]](https://huggingface.co/AbrahamPJ/minimax-h3-ref2va-pruned-q4_0-gguf/resolve/main/h3_ref2va_pruned_q4_0.gguf) |

</details>

*⚠️ **AbrahamPJ Q4_0** is requantized from Abiray's pruned Ref2VA Q4_K_M for the [Nightmare Mobile](https://github.com/AbrahamPaulJ/nightmare-mobile) Android NPU path; flattened AdaLN / projection tensors were reshaped for stable-diffusion.cpp, so it is not a stock ComfyUI-GGUF file.*

<p id="finetunes" align="center">· · · · · · · · · · · · · ·</p>

#### Fine-tuned Checkpoints

Stock-compatible quants for the **10Eros_Max** fine-tune of MiniMax-H3, with the fine-tuned QKV weights of blocks 0–31 preserved. No custom node or ComfyUI core patch required. ([DmitryDB/MiniMax-H3-10Eros-Max-Quants](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-Quants))

| Variant | Precision | Method | Size | Download |
| :--- | :---: | :--- | :---: | :--- |
| FL2VA 10Eros | ![int8][badge-int8] | ConvRot Lean | 21.91 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-Quants/resolve/main/FL2VA/10Eros_Max_H3_FL2VA-INT8-ConvRot-HQ.safetensors) |
| FL2VA 10Eros | ![int8][badge-int8] | ConvRot | 20.94 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-Quants/resolve/main/FL2VA/10Eros_Max_H3_FL2VA-INT8-ConvRot.safetensors) |
| FL2VA 10Eros | ![nvfp4][badge-nvfp4] | NVFP4 | 13.60 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-Quants/resolve/main/FL2VA/10Eros_Max_H3_FL2VA-NVFP4-HQ.safetensors) |
| FL2VA 10Eros | ![nvfp4][badge-nvfp4] | NVFP4 | 10.86 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-Quants/resolve/main/FL2VA/10Eros_Max_H3_FL2VA-NVFP4.safetensors) |

Patch-required FL2VA for the **10Eros_Max** fine-tune. DT-sQKV edition ([DmitryDB/MiniMax-H3-10Eros-Max-DT-sQKV](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-DT-sQKV)):

| Variant | Precision | Method | Size | Download |
| :--- | :---: | :--- | :---: | :--- |
| FL2VA 10Eros | ![int8][badge-int8] | ⚠️ DT-sQKV ConvRot | 21.00 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/MiniMax-H3-10Eros-Max-DT-sQKV/resolve/main/FL2VA/10Eros_Max_H3_FL2VA-DT-sQKV-INT8-ConvRot.safetensors) |

[Sakura H3 Hybrid Anime](https://civitai.red/models/3077672) is an anime-oriented full H3 fine-tune (bf16; also handles general video).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Sakura H3 Hybrid Anime | ![bf16][badge-bf16] | 37.8 GB | [![][badge-civitai]](https://civitai.red/models/3077672) |


#### H3 × Z-Image Graft (joeygambino)

Z-Image's spatial-attention profile grafted onto H3's engine (`zs05` = late-block gains, dose 0.5) — richer sets and textures, same identity, no per-shot sharpening creep. Native ComfyUI cuts load with the plain **Load Diffusion Model** node (ComfyUI 0.32+); GGUF quants for the [GGUF repo](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-GGUF) (fl2va/ref2va × curve/standard, Q4_0–Q8_0 + Q3mix, 10.7–24.1 GB). RTX 30/40: the GGUF repo is 4–8× faster than any 4-bit comfy-native arm on Ampere.

| Variant | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| fl2va pruned zs05 | ![bf16][badge-bf16] | — | see [repo](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native) |
| ref2va pruned zs05 (master) | ![bf16][badge-bf16] | 37.46 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/minimax_h3_ref2va_pruned_zs05_bf16.safetensors) |
| fl2va pruned zs05 · int8_convrot | ![int8][badge-int8] | 31.69 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/minimax_h3_fl2va_zs05_int8_convrot.safetensors) |
| ref2va pruned zs05 · int8_convrot | ![int8][badge-int8] | 19.53 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/minimax_h3_ref2va_pruned_zs05_int8_convrot.safetensors) |
| fl2va pruned zs05 | ![fp8][badge-fp8] | 19.52 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-fl2va-pruned-zs05-comfy-fp8.safetensors) |
| ref2va pruned zs05 | ![fp8][badge-fp8] | 19.52 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-fp8.safetensors) |
| ref2va pruned zs05 | ![fp8][badge-fp8] e5m2 | 19.52 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-fp8e5m2.safetensors) |
| fl2va / ref2va pruned zs05 | ![int8][badge-int8] comfy | 19.53 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-fl2va-pruned-zs05-comfy-int8.safetensors) ┊ [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-int8.safetensors) |
| fl2va / ref2va pruned zs05 | ![mxfp8][badge-mxfp8] | 20.08 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-fl2va-pruned-zs05-comfy-mxfp8.safetensors) ┊ [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-mxfp8.safetensors) |
| fl2va / ref2va pruned zs05 | ![nvfp4][badge-nvfp4] | 11.67 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-fl2va-pruned-zs05-comfy-nvfp4.safetensors) ┊ [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-nvfp4.safetensors) |
| fl2va / ref2va pruned zs05 | w4a8 | 11.68 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-fl2va-pruned-zs05-comfy-w4a8.safetensors) ┊ [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-w4a8.safetensors) |
| ref2va pruned zs05 | w4a4 | 10.56 GB | [![][gh-joeygambino]](https://huggingface.co/joeygambino/MiniMax-H3-x-Z-Image-native/resolve/main/MiniMax-H3-ref2va-pruned-zs05-comfy-w4a4.safetensors) |

#### H3 × Z-Image FL2VA+Ref2VA Hybrid (hoidhxd)

Community hybrid of joeygambino's ZS05 INT8 checkpoints: **FL2VA base with REF2VA `adaln_proj` blocks 25–49** (b25-49 strategy; final layer stays FL2VA). Raw-tensor splice — no dequant/requant. Research/experimental; not claimed better than either source. Load as a diffusion model. ([repo](https://huggingface.co/hoidhxd/MiniMax-H3-x-Z-Image-hybrid))

| Variant | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Hybrid b25-49 zs05 | ![int8][badge-int8] | 19.53 GiB | [![][gh-hoidhxd]](https://huggingface.co/hoidhxd/MiniMax-H3-x-Z-Image-hybrid/resolve/main/minimax_h3_hybrid_fl2va_ref2va_zs05_b25-49_int8.safetensors) |

#### Pruned Ref-Delta Fused r1024 (xmarre)

Native ComfyUI single-file conversion of [`diffusers-modular/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024`](https://huggingface.co/diffusers-modular/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024) — a fused checkpoint carrying the Ref2VA delta LoRA at rank 1024 on the pruned base (see also ethanfel's unfused delta adapters in [LoRA → All LoRAs](#lora)). Diffusion transformer only; use stock H3 TE + VAEs. INT8 variants keep `fc2` in BF16; validated end-to-end in ComfyUI. MiniMax H3 Community License.

| Variant | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| BF16 native conversion | ![bf16][badge-bf16] | 37.47 GiB | [![][gh-xmarre]](https://huggingface.co/xmarre/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024-ComfyUI/resolve/main/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024-comfy.safetensors) |
| INT8 tensorwise · fc2 bf16 | ![int8][badge-int8] | 23.12 GiB | [![][gh-xmarre]](https://huggingface.co/xmarre/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024-ComfyUI/resolve/main/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024-comfy-int8-fc2bf16.safetensors) |
| INT8 ConvRot gs256 · fc2 bf16 | ![int8][badge-int8] | 23.13 GiB | [![][gh-xmarre]](https://huggingface.co/xmarre/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024-ComfyUI/resolve/main/MiniMax-H3-Pruned-Ref-Delta-Fused-r1024-comfy-int8-convrot-fc2bf16.safetensors) |

*Keyless follow-up: [xmarre/MiniMax-H3-Keyless](https://github.com/xmarre/MiniMax-H3-Keyless) is the production design spec for a **Keyless Attention** derivative of the BF16 checkpoint — keyless attention and value-space routing, with INT8 ConvRot as a first-class deployment target. Spec-only at this stage: no trained checkpoint, CUDA kernel, or measured speedup is claimed.*

#### 10Eros-Max (TenStrip) — NSFW Grafted Checkpoints

⚠️ **NSFW (adult content).** Merged-checkpoint family by [TenStrip](https://huggingface.co/TenStrip/10Eros-Max) — grafts adult character data from LTX 2.3 (Sulphur lineage), Wan 2.2 and Krea 2 into MiniMax-H3's attention layers while preserving H3's visual and audio quality; built on the delta1024 H3 merge. Grafting methodology is open-sourced in the repo. License: MiniMax H3 Community License **plus** each source model's community license for the grafted portions. Sampling on beta4: euler/simple 6–8 steps; beta3 is effectively T2V-only. INT8 mirrors: [cicalooo/10Eros-Max-h3-int8-convrot](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| TURBO-hybrid beta4 (current) | ![bf16][badge-bf16] | 37.46 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta4.safetensors) |
| TURBO-hybrid beta4 · ConvRot | ![int8][badge-int8] | 19.53 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta4_int8_convrot.safetensors) |
| TURBO-hybrid beta3 · T2V-only | ![bf16][badge-bf16] | 37.47 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta3.safetensors) |
| TURBO-hybrid beta3 · ConvRot | ![int8][badge-int8] | 19.54 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot.safetensors) |
| TURBO ref2va beta2 | ![bf16][badge-bf16] | 37.47 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO_ref2va_beta2.safetensors) |
| fl2va beta2 pruned | ![bf16][badge-bf16] | 37.46 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_fl2va_beta2_pruned.safetensors) |
| ref2va beta2 pruned | ![bf16][badge-bf16] | 37.46 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_ref2va_beta2_pruned.safetensors) |

**Beta5 testing line** — [TenStrip/LTX2.3-10Eros_Version-Testing](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing) (⚠️ gated — manual access approval). Despite the LTX2.3 repo name, the files are H3 checkpoints (`10Eros_Max_h3_*`): TURBO-hybrid and non-turbo hybrid beta5 in BF16 (37.46 GB) and INT8 (19.53 GB), plus W4A8 variants — `graft_preserving` (17.88 GB, with a quality report) and a `14gb_optimized` build (13.04 GB, turbo-hybrid only).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| TURBO-hybrid beta5 | ![bf16][badge-bf16] | 37.46 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5.safetensors) |
| TURBO-hybrid beta5 · int8 | ![int8][badge-int8] | 19.53 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5_int8.safetensors) |
| TURBO-hybrid beta5 · w4a8 14 GB-optimized | w4a8 | 13.04 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5_w4a8_14gb_optimized.safetensors) |
| hybrid beta5 (no turbo) | ![bf16][badge-bf16] | 37.46 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_hybrid_beta5.safetensors) |
| hybrid beta5 · int8 | ![int8][badge-int8] | 19.53 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_hybrid_beta5_int8.safetensors) |
| hybrid beta5 · w4a8 graft-preserving | w4a8 | 17.88 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_hybrid_beta5_w4a8_graft_preserving.safetensors) |

#### Viggle-Animate (Viggle)

**Character replacement in video from a single repainted frame** — [Viggle](https://viggle.ai/h3)'s product model: a **33.1 B full finetune of MiniMax-H3's `ref2va` transformer**, jointly distilled with DMD to **three forward passes**. Two inputs only — a driving video and one of that video's own frames with the character repainted — and the model propagates the edit across the shot while motion, camera and timing stay untouched. No pose estimator, segmentation mask, background plate or face tracker needed. Diffusers-format release ([repo](https://huggingface.co/Viggle/Viggle-Animate)): 14-shard `transformer/` plus a 2.48 GB DMD LoRA, and an HF Space demo. MiniMax H3 Community License.

*ComfyUI-ready quant:* [silveroxides/MiniMax-H3_tests · `viggle-animate-quant/`](https://huggingface.co/silveroxides/MiniMax-H3_tests/tree/main/viggle-animate-quant) hosts `minimax_h3_ref2va_viggle-int8-convrot.safetensors` (31.7 GB) — an INT8 ConvRot conversion of the Viggle-Animate `ref2va` transformer for ComfyUI (Comfy Kitchen format).

#### Singularity HDR Fusion (WarmBloodAban)

**Minimax-h3_Singularity** — comprehensive fine-tuned fusion model for H3 by [WarmBloodAban](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity): a strategic fusion of key checkpoints (the `ref`, `fl`, and `b25-49` hybrid lineage) followed by deep high-step fine-tuning and three days of pruning / weight optimization to fix high-step artifacts. Native T2V / I2V / Ref2V / V2V support in ComfyUI. Apache-2.0; online demo on RunningHub. The repo also ships an enhanced [prompt-writing specification](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/blob/main/MiniMax_H3_Singularity_Prompt_Writing_Specification_Enhanced_EN.md) for the structured six-section prompt format; author pairs it with the 4-step ref2v turbo LoRA for fast inference.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Singularity ref2va v1.3 | ![int8][badge-int8] | 31.67 GB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/resolve/main/Minimax-h3_Singularity_ref2va_v1.3_int8.safetensors) |
| Singularity ref2va v1.3 · pruned | ![int8][badge-int8] | 19.53 GB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/resolve/main/Minimax-h3_Singularity_ref2va_Pruned_v1.3_int8.safetensors) |
| Singularity ref2va v1.3 · pruned W4A8 | ![w4a8][badge-w4a8] | 10.96 GB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/resolve/main/Minimax-h3_Singularity_ref2va_v1.3_Pruned_w4a8.safetensors) |
| Singularity ref2va v2 | ![bf16][badge-bf16] | 61.73 GB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/resolve/main/Minimax-h3_Singularity_ref2va_v2_bf16.safetensors) |
| Singularity ref2va v2 | ![int8][badge-int8] | 31.67 GB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/resolve/main/Minimax-h3_Singularity_ref2va_v2_int8.safetensors) |
| Singularity ref2va v2 · pruned | ![int8][badge-int8] | 19.53 GB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/resolve/main/Minimax-h3_Singularity_ref2va_v2_pruned_int8.safetensors) |

*■ **V2** — expanded action coverage, stronger prompt adherence, an audio-reference conditioning fix (audio refs now shift character colour tone) and stronger style rendering.*
**GGUF quants** by [Abiray](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF) — K-quant / Q8_0 with sensitive layers preserved in F32; load with the stock ComfyUI-GGUF loader and pair with the [Abiray GGUF text encoder](#text-encoder).

| GGUF quant | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Q3_K_M | ![Q3_K_M][badge-Q3_K_M] | 8.9 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q3_K_M.gguf) |
| Q4_K_S | ![Q4_K_S][badge-Q4_K_S] | 11.6 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q4_K_S.gguf) |
| Q4_K_M · recommended for 12 GB | ![Q4_K_M][badge-Q4_K_M] | 11.6 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q4_K_M.gguf) |
| Q5_K_S | ![Q5_K_S][badge-Q5_K_S] | 14.1 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q5_K_S.gguf) |
| Q5_K_M · recommended for 16 GB | ![Q5_K_M][badge-Q5_K_M] | 14.1 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q5_K_M.gguf) |
| Q6_K | ![Q6_K][badge-Q6_K] | 16.7 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q6_K.gguf) |
| Q8_0 · near-lossless | ![Q8_0][badge-Q8_0] | 21.6 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-Singularity-GGUF/resolve/main/Minimax-H3-Singularity-Q8_0.gguf) |

#### Singularity-Turbo Bakes (ms13d)

**Singularity-Turbo** — Singularity with a turbo LoRA statically fused and re-quantized to int8 tensorwise ConvRot — [ms13d](https://huggingface.co/ms13d/Minimax-h3-Singularity-TURBO). Three of the five files ship a per-file `.md` recipe. None share a SHA256 with the matching WarmBloodAban file — distinct bakes, not mirrors.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Singularity v1.3 pruned · TURBO eros5 | ![int8][badge-int8] | 19.53 GB | [![][gh-ms13d]](https://huggingface.co/ms13d/Minimax-h3-Singularity-TURBO/resolve/main/Minimax-h3_Singularity_ref2va_Pruned_v1.3_TURBO-eros5_int8.safetensors) |
| Singularity v1.3 pruned · TURBO lx768new | ![int8][badge-int8] | 19.53 GB | [![][gh-ms13d]](https://huggingface.co/ms13d/Minimax-h3-Singularity-TURBO/resolve/main/Minimax-h3_Singularity_ref2va_Pruned_v1.3_TURBO-lx768new_int8.safetensors) |
| Singularity v2 pruned · TURBO ref768 8s+4s | ![int8][badge-int8] | 19.61 GB | [![][gh-ms13d]](https://huggingface.co/ms13d/Minimax-h3-Singularity-TURBO/resolve/main/Minimax-h3_Singularity_ref2va_v2_TURBO-ref768-8s0.5-4s0.5_int8.safetensors) |
| Singularity v2 pruned · FL AdaLN 0-24 | ![int8][badge-int8] | 19.61 GB | [![][gh-ms13d]](https://huggingface.co/ms13d/Minimax-h3-Singularity-TURBO/resolve/main/Minimax-h3_Singularity_ref2va_v2_fladaln0-24_pruned_int8.safetensors) |
| Singularity v2 pruned | ![int8][badge-int8] | 19.61 GB | [![][gh-ms13d]](https://huggingface.co/ms13d/Minimax-h3-Singularity-TURBO/resolve/main/Minimax-h3_Singularity_ref2va_v2_pruned_int8.safetensors) |

#### Hybrid DMAD/PDMD (OliviaRossi)

Accelerated FL2VA/Ref2VA hybrid checkpoint with DMAD and PDMD distillation baked in; no LoRA loader needed. ⚠️ The W6A8_G32 build needs `comfy-kitchen` sub-byte bitpacking. [OliviaRossi](https://huggingface.co/OliviaRossi/Minimax-H3-Hybrid-DMAD-PDMD). MiniMax H3 Community License. [CivitAI mirror](https://civitai.red/models/3035549).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Hybrid DMAD/PDMD · INT8 ConvRot | ![int8][badge-int8] | 18.89 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-Hybrid-DMAD-PDMD/resolve/main/Minimax-H3-Hybrid-DMAD-PDMD_int8.safetensors) |
| Hybrid DMAD/PDMD · W6A8_G32 | ![w6a8][badge-w6a8] | 14.81 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-Hybrid-DMAD-PDMD/resolve/main/Minimax-H3-Hybrid-DMAD-PDMD_w6a8_g32.safetensors) |

#### Singularity V3 (DataifyResearch)

**Singularity V3** — Ref2VA fine-tune by AIGC-Singularity and the Dataify team with selected FL2VA layers merged in; aimed at combat, camera work, character performance and audio. ⚠️ MiniMax H3 Community License with territorial restrictions. [Repo](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3)

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Singularity ref2va v3 | ![bf16][badge-bf16] | 61.73 GB | [![][gh-DataifyResearch]](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3/resolve/main/Minimax-h3_Singularity_ref2va_v3_bf16.safetensors) |
| Singularity ref2va v3 | ![int8][badge-int8] | 31.67 GB | [![][gh-DataifyResearch]](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3/resolve/main/Minimax-h3_Singularity_ref2va_v3_int8.safetensors) |
| Singularity ref2va v3 · pruned | ![int8][badge-int8] | 19.53 GB | [![][gh-DataifyResearch]](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3/resolve/main/Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors) |

#### MiniMax-H3-Looped (ModelsLab)

**MiniMax-H3-Looped** — diffusers-format H3 checkpoint with a recurrent-depth adapter and clean-audio, speech-gated training for steadier motion and cleaner silence; built on pi-H3 1.5 and Singularity V3. ⚠️ Needs the [ModelsLab/MiniMax-H3-Looped](https://github.com/ModelsLab/MiniMax-H3-Looped) pipeline (`from_pretrained`), not a ComfyUI drop-in. MiniMax H3 Community License.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Looped H3 · pruned Ref2VA transformer | ![int8][badge-int8] | 19.53 GB | [![][gh-ModelsLab]](https://huggingface.co/ModelsLab/MiniMax-H3-Looped/resolve/main/transformer_ref/Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors) |
| Looped H3 adapter v2.1 | ![bf16][badge-bf16] | 86.7 MB | [![][gh-ModelsLab]](https://huggingface.co/ModelsLab/MiniMax-H3-Looped/resolve/main/looped_adapter/looped_h3_adapter.safetensors) |
| pi-H3 step23 aligned | ![fp16][badge-fp16] | 480.1 MB | [![][gh-ModelsLab]](https://huggingface.co/ModelsLab/MiniMax-H3-Looped/resolve/main/pih3_step23_aligned/diffusion_pytorch_model.safetensors) |

#### PRISM — Singularity × 10Eros-Max (OliviaRossi)

**PRISM** — weight-space merge of WarmBloodAban's Singularity V2 BF16 with TenStrip's 10Eros-Max 8-step TURBO beta6/beta7 BF16 via a custom PRISM-v2 algorithm — [OliviaRossi](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM). The int8 / w6a8 builds carry `pruned: curve_rank8` in `__metadata__`; the fp16 build carries only the merge provenance. ⚠️ Requires the companion `adaln_affine.safetensors` side-file; one source is the NSFW 10Eros-Max graft; the fp16 `__metadata__` names beta6 while `merge_recipe.json` names beta7 as source_b. The int8HQ PikaFlex / beta7 builds reference a `FastH3_Omni_support_bf16.safetensors` side-file that is **not shipped** in the repo. [CivitAI mirror](https://civitai.red/models/3019421). A newer **Singularity V3 x 10Eros-Max Raw** Ref2VA merge ships pruned BF16 and INT8 ConvRot builds with no turbo LoRA baked in.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| PRISM fp16 | ![fp16][badge-fp16] | 61.70 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/Minimax-h3_Singularity_x_10Eros-Max_PRISM_fp16.safetensors) |
| PRISM int8 | ![int8][badge-int8] | 18.89 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/Minimax-h3_Singularity_x_10Eros-Max_PRISM_int8.safetensors) |
| PRISM w6a8 | ![w6a8][badge-w6a8] | 14.81 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/Minimax-h3_Singularity_x_10Eros-Max_PRISM_w6a8.safetensors) |
| PRISM DMAD/PDMD int8 | ![int8][badge-int8] | 18.89 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/PRISM_DMAD_PDMD_int8.safetensors) |
| PRISM DMAD/PDMD w6a8 g32 | ![w6a8][badge-w6a8] | 14.81 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/PRISM_DMAD_PDMD_w6a8_g32.safetensors) |
| PRISM2 PikaFlex 0.85 int8HQ | ![int8][badge-int8] | 18.81 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/10Eros_Max_SingularityV2_PRISM2_PikaFlex_0.85_int8HQ.safetensors) |
| PikaFlex 0.85 int8HQ | ![int8][badge-int8] | 21.32 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/10Eros_Max_SingularityV2_PikaFlex_0.85_int8HQ.safetensors) |
| PikaFlex 1.00 int8HQ | ![int8][badge-int8] | 21.32 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/10Eros_Max_SingularityV2_PikaFlex_1.00_int8HQ.safetensors) |
| 8step TURBO beta7 int8HQ | ![int8][badge-int8] | 21.32 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_SingularityV2_int8HQ.safetensors) |
| TURBO-hybrid beta5 v1.3 int8 | ![int8][badge-int8] | 19.53 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5_Singularity_v1.3_int8.safetensors) |
| SingularityV3 x 10ErosMax Raw · pruned BF16 | ![bf16][badge-bf16] | 37.54 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA/resolve/main/Minimax-h3_SingularityV3_x_10ErosMaxRaw_ref2va_pruned_bf16.safetensors) |
| SingularityV3 x 10ErosMax Raw · pruned INT8 ConvRot | ![int8][badge-int8] | 19.61 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA/resolve/main/Minimax-h3_SingularityV3_x_10ErosMaxRaw_ref2va_pruned_int8_convrot.safetensors) |

#### Sulphur3 + 10Eros-Max Merges (OliviaRossi)

⚠️ **NSFW (adult content).** Full-checkpoint merges built on TenStrip's 10Eros-Max graft, with distillation LoRAs baked in. The TriPrism build adds Singularity V2, LightX2V Turbo-Fusion and the Realism Slider; ⚠️ the card's filenames for it are outdated, use the tree's. MiniMax H3 Community License plus upstream terms.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Sulphur3 + 10Eros-Max | ![bf16][badge-bf16] | 37.54 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-Merge/resolve/main/Minimax-H3-Sulphur3-10Erosmax-Merge_bf16.safetensors) |
| Sulphur3 + 10Eros-Max | ![int8][badge-int8] | 19.61 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-Merge/resolve/main/Minimax-H3-Sulphur3-10Erosmax-Merge_int8_convrot.safetensors) |
| TriPrism TurboFusion | ![bf16][badge-bf16] | 37.54 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion/resolve/main/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_bf16.safetensors) |
| TriPrism TurboFusion | ![int8][badge-int8] | 19.61 GB | [![][gh-OliviaRossi]](https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion/resolve/main/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_int8_convrot.safetensors) |
#### Remix (FX-FeiHou)

**Remix** — hierarchical recombination of two H3 branches at targeted response blocks, with AdaLN handled separately and LoRA contributions statically fused — [FX-FeiHou](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix). ⚠️ Requires the [ComfyUI-FeiHou-Easy-H3](https://github.com/FX-FeiHou/ComfyUI-FeiHou-Easy-H3) node pack.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Remix v0.6 | ![bf16][badge-bf16] | 61.70 GB | [![][gh-FX--FeiHou]](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix/resolve/main/FeiHou_MiniMax-H3_Remix_v0.6.safetensors) |
| Remix v0.6 · int8 ConvRot v2 | ![int8][badge-int8] | 31.67 GB | [![][gh-FX--FeiHou]](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix/resolve/main/FeiHou_MiniMax-H3_Remix_v0.6_int8_convrot_v2.safetensors) |
| Remix HSA turbo v0.8 · int8 ConvRot HQ | ![int8][badge-int8] | 45.95 GB | [![][gh-FX--FeiHou]](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix/resolve/main/FeiHou_MiniMax-H3_Remix_HSA_turbo_v0.8_int8_convrotHQ.safetensors) |
| Remix HSA turbo v0.8 · int8 ConvRot HQ · pruned | ![int8][badge-int8] | 21.68 GB | [![][gh-FX--FeiHou]](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix/resolve/main/FeiHou_MiniMax-H3_Remix_HSA_turbo_v0.8_int8_convrotHQ_pruned.safetensors) |
| Remix v0.5 · INT8 ConvRot | ![int8][badge-int8] | 45.95 GB | [![][gh-FX--FeiHou]](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix/resolve/main/FeiHou_MiniMax-H3_Remix_v0.5.safetensors) |
| Remix HSA v0.7 · INT8 ConvRot | ![int8][badge-int8] | 31.70 GB | [![][gh-FX--FeiHou]](https://huggingface.co/FX-FeiHou/MiniMax-H3-Remix/resolve/main/FeiHou_MiniMax-H3_Remix_HSA_v0.7.safetensors) |
#### FastH3 DMD2 Distillation (FastVideo)

Official **data-free DMD2 few-step distillation** of MiniMax-H3 FL2VA by the FastVideo team (hao-ai-lab): 50-step base sampled in **4 steps**, joint video+audio, 768×1344 @ 124 frames. Diffusers-format full pipeline (only `transformer/` differs from base). Preview status — quality still maturing on high-motion detail. MiniMax H3 Community License. A ComfyUI-ready LoRA extraction of this checkpoint by drozbay is listed under [Turbo](#checkpoints).

> ℹ️ Note: `Beidouqixing/MiniMax-H3-DMD2-4step` (previously circulated link) is dead (HF 404) — FastVideo's repos are the canonical DMD2 distills.

**8-step V2 — ComfyUI repack** — the current FastH3 line, [FastVideo/FastVideo-FastH3-8-Step-V2](https://huggingface.co/FastVideo/FastVideo-FastH3-8-Step-V2), repackaged by FastVideo as **ComfyUI single-file diffusion models** in [FastVideo/FastVideo-FastH3-Comfy](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy): drop the files straight into `models/diffusion_models/` + `models/vae/` and load with the stock **Load Diffusion Model** node — no custom loader, no diffusers folder layout. Only the transformer is FastH3; the VAEs are stock H3 (plus an INT8 ConvRot video VAE). Apache-style community license (MiniMax H3 Community License Agreement).

| File | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| `fastvideo_fasth3_8step_v2_pruned_bf16` | ![bf16][badge-bf16] | 41.1 GB | [![][gh-FastVideo]](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_bf16.safetensors) |
| `fastvideo_fasth3_8step_v2_pruned_int8_convrot` | ![int8][badge-int8] | 20.6 GB | [![][gh-FastVideo]](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors) |
| `minimax_h3_video_vae_int8_convrot` | ![int8][badge-int8] | 2.6 GB | [![][gh-FastVideo]](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |

*If you already own the pruned FL2VA checkpoint, [Nynxz/ComfyUI-FastH3Patcher](https://github.com/Nynxz/ComfyUI-FastH3Patcher) reconstructs FastH3 from it with a 4.0 GB patch (149 MB adaLN-only) instead of re-downloading 41 GB — see the node table.*

#### FastH3 & Specialized Quants (NVFP4 / Nunchaku)

Distilled / rotated / Nunchaku-packed checkpoints that need a **custom loader node** (not the stock diffusion-model loader). NVFP4 rows are Blackwell SM120 (native NVFP4); Nunchaku-Lite rows are rootonchair's SVDQuant packs of the T2VA transformer for [Nunchaku Lite](https://github.com/mit-han-lab/nunchaku) — data-free and calibrated builds, both diffusers-native one-line `from_pretrained` loads.

| Checkpoint | Precision | Method | Size | Loader | Download |
| :--- | :---: | :--- | :---: | :--- | :--- |
| FastH3 4-step (pottokao) · rotated NVFP4 | ![nvfp4][badge-nvfp4] | Rotated NVFP4 | 12.8 GB | [H3RotNVFP4Loader](https://github.com/pottokao/H3-RotNVFP4-ComfyUI-Loader) | [![][gh-pottokao]](https://huggingface.co/pottokao/MiniMax-H3-FastH3-NVFP4-rotated/resolve/main/h3_fasth3_T1.safetensors) |
| FastH3 8-step (pottokao) · rotated NVFP4 · higher quality | ![nvfp4][badge-nvfp4] | Rotated NVFP4 | 12.5 GB | [H3RotNVFP4Loader](https://github.com/pottokao/H3-RotNVFP4-ComfyUI-Loader) | [![][gh-pottokao]](https://huggingface.co/pottokao/MiniMax-H3-NVFP4-rotated/resolve/main/h3_base_T1.safetensors) |
| FastVideo INT8→NVFP4 (LoboForge) | ![nvfp4][badge-nvfp4] | NVFP4 | 14.5 GB | NVFP4 (Blackwell SM120) | [![][gh-LoboForge]](https://huggingface.co/LoboForge/minimax-h3-fastvideo-nvfp4/resolve/main/minimax_h3_fastvideo_vsa_datafree_1300step_4step_nvfp4.safetensors) |
| Nunchaku-Lite NVFP4 (rootonchair) | ![nvfp4][badge-nvfp4] | SVDQuant NVFP4 (Nunchaku Lite) | ~19 GB | Diffusers / [Nunchaku Lite](https://github.com/mit-han-lab/nunchaku) | [![][gh-rootonchair]](https://huggingface.co/rootonchair/MiniMax-H3-nunchaku-lite-nvfp4) |
| Nunchaku-Lite INT4 (rootonchair) | ![int4][badge-int4] | SVDQuant INT4 (Nunchaku Lite) | ~18.4 GB | Diffusers / [Nunchaku Lite](https://github.com/mit-han-lab/nunchaku) | [![][gh-rootonchair]](https://huggingface.co/rootonchair/MiniMax-H3-nunchaku-lite-int4) |

#### QuantFunc 4-bit (INT4 v3 / NVFP4)

INT4, NVFP4 and INT8 ConvRot quantized FL2VA / Ref2VA checkpoints plus matching 4-bit video VAEs — [QuantFunc](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit). ⚠️ Needs [ComfyUI-QuantFunc](https://github.com/QuantFunc/ComfyUI-QuantFunc) or the QuantFunc Python SDK — not stock loaders. MiniMax H3 Community License.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| FL2VA 4-step | ![int4][badge-int4] | 10.57 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_fl2va_4step_quantfunc_int4.safetensors) |
| FL2VA 6-step | ![int4][badge-int4] | 10.57 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_fl2va_6step_quantfunc_int4.safetensors) |
| Ref2VA 4-step | ![int4][badge-int4] | 10.57 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_ref2va_4step_quantfunc_int4.safetensors) |
| Ref2VA 6-step | ![int4][badge-int4] | 10.57 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_ref2va_6step_quantfunc_int4.safetensors) |
| FL2VA 4-step · NVFP4 | ![nvfp4][badge-nvfp4] | 11.67 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_fl2va_4step_quantfunc_nvfp4.safetensors) |
| FL2VA 6-step · NVFP4 | ![nvfp4][badge-nvfp4] | 11.67 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_fl2va_6step_quantfunc_nvfp4.safetensors) |
| Ref2VA 4-step · NVFP4 | ![nvfp4][badge-nvfp4] | 11.67 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_ref2va_4step_quantfunc_nvfp4.safetensors) |
| Ref2VA 6-step · NVFP4 | ![nvfp4][badge-nvfp4] | 11.67 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_ref2va_6step_quantfunc_nvfp4.safetensors) |
| Fast VAE 24L | ![int4][badge-int4] | 1.12 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_fast_vae_24L_quantfunc_int4.safetensors) |
| Fast VAE 24L · NVFP4 | ![nvfp4][badge-nvfp4] | 1.21 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_fast_vae_24L_quantfunc_nvfp4.safetensors) |
| Video VAE 36L | ![int4][badge-int4] | 1.50 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_video_vae_36L_quantfunc_int4.safetensors) |
| Video VAE 36L · NVFP4 | ![nvfp4][badge-nvfp4] | 1.63 GB | [![][gh-QuantFunc]](https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit/resolve/main/minimax_h3_video_vae_36L_quantfunc_nvfp4.safetensors) |

*Also ships FL2VA 6-step / Ref2VA 4-step / Ref2VA 6-step INT8 ConvRot DiTs (19.53 GB), an INT8 Fast VAE (2.20 GB) and BF16 Flex adapters (1.82 GB each).*

#### Mixed Quantization (taxexempt)

**Layer-wise mixed-precision** checkpoints — sensitive layers keep higher precision while tolerant ones drop further, for a better quality / VRAM / size balance than a uniform quant. Loads in recent ComfyUI builds with quantization support (comfy-kitchen); NVFP4/MXFP8 variants target Blackwell. Post-training quantization only — no retraining. [Repo](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants)

| Checkpoint | Precision | Method | Size | Download |
| :--- | :---: | :--- | :---: | :--- |
| `minimax_h3_fl2va_pruned_bf16_fast_blkwl` | ![bf16][badge-bf16] | BF16 (Blackwell-tuned mix) | 12.5 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_bf16_fast_blkwl.safetensors) |
| `minimax_h3_fl2va_pruned_bf16_mixedq_blkwl` | ![bf16][badge-bf16] | BF16 + mixed quant layers (Blackwell) | 12.5 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_bf16_mixedq_blkwl.safetensors) |
| `minimax_h3_fl2va_pruned_bf16_w4a8_int8_convrot_mix` | ![int8][badge-int8] | W4A8 + INT8 ConvRot mix | 12.5 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_bf16_w4a8_int8_convrot_mix.safetensors) |
| `minimax_h3_ref2va_pruned_bf16_mixedq_bal` | ![bf16][badge-bf16] | BF16 + mixed quant layers (balanced) | 12.5 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_bf16_mixedq_bal.safetensors) |
| `10Eros_Max_h3_TURBO-hybrid_beta4_nvfp4_mxfp8_bf16_mix` | ![nvfp4][badge-nvfp4] | NVFP4 + MXFP8 + BF16 mix | 12.5 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/10Eros_Max_h3_TURBO-hybrid_beta4_nvfp4_mxfp8_bf16_mix.safetensors) |
| `10Eros_Max_h3_TURBO-hybrid_beta4_w4a8_int8_convrot_bf16_mix` | ![int8][badge-int8] | W4A8 + INT8 ConvRot + BF16 mix | 15.6 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/10Eros_Max_h3_TURBO-hybrid_beta4_w4a8_int8_convrot_bf16_mix.safetensors) |
| `h3ErosMax_beta3__bf16_w4a8_int8_convrot_mix` | ![int8][badge-int8] | W4A8 + INT8 ConvRot + BF16 mix | 12.5 GB | [![][gh-taxexempt]](https://huggingface.co/taxexempt/Custom-MiniMaX-H3-mixed-quants/resolve/main/diffusion_models/h3ErosMax_beta3__bf16_w4a8_int8_convrot_mix.safetensors) |

#### Community Merged Checkpoints (EllaPriest45)

Civitai-backup repo of **merged / pre-quantized full checkpoints** — mostly community fine-tunes with a Turbo LoRA already baked in, published as ready-to-load single files. ⚠️ Mixed provenance and licensing (originals are Civitai uploads, credit to the original creators); verify rights before redistributing. Base repo: [EllaPriest45/MinimaxH3_Checkpoints](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints).

| Checkpoint | Base | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :--- |
| `10eros ref2va` (fl2va 1.0 str, ref2va 0.7–0.8 str, no turbo LoRA) | Ref2VA | ![bf16][badge-bf16] | 12.2 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/10eros%20ref2va%20-%20MinimaxH3%20-%20fl2va%201str%2Cref2va%200.7-0.8str%2Cno%20turbo%20lora.safetensors) |
| `DaSiWa Hybrid Turbo v3.0` (REF2VA pruned) | Ref2VA | ![int8][badge-int8] | 19.5 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/DaSiWa%20Hybrid%20Turbo%20v3.0%20REF2VA%20Pruned%20INT8%20-%20MinimaxH3%20-%20euler%2Bsimple%2Cshift%20video%206-12%2Caudio%203-5%2C4-8steps.safetensors) |
| `Heptagram Turbo` (REF2VA+FL2VA) | Hybrid | ![int8][badge-int8] | 19.4 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/Heptagram%20Turbo%20REF2VA%2BFL2VA%20-%20MinimaxH3%20-%204-8steps%2Cshift%20video%206-16%2Caudio%203%2Cresmultistep%2Bsimple.safetensors) |
| `Eros Max beta5 Turbo` | FL2VA | ![int8][badge-int8] | 19.5 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/Eros%20Max%20beta5%20Turbo%20INT8%20-%20MinimaxH3.safetensors) |
| `MiniMax-H3 FL2VA W4E8` (10 steps, 544×960, 243 frames) | FL2VA | w4e8 | 11.7 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/MiniMax-H3%20FL2VA%20W4E8%20-%20MinimaxH3%20-%2010steps%2C544x960%2C243frames.safetensors) |
| `MiniMax-H3 REF2VA W4E8` (10 steps, 544×960, 243 frames) | Ref2VA | w4e8 | 11.7 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/MiniMax-H3%20REF2VA%20W4E8%20-%20MinimaxH3%20-%2010steps%2C544x960%2C243frames.safetensors) |
| `MiniMax-H3 FL2VA-Curve Q5_1` | FL2VA | ![Q5_1][badge-Q5_1] | 14.2 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/MiniMax-H3%20FL2VA-Curve%20Q5_1%20-%20MinimaxH3.gguf) |
| `MiniMax-H3 REF2VA-Curve Q5_1` (0.6 str, 8 steps) | Ref2VA | ![Q5_1][badge-Q5_1] | 14.2 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/MiniMax-H3%20REF2VA-Curve%20Q5_1%20-%20MinimaxH3%20-%200.6str%2C8steps.gguf) |
| `PinkCherry v1.8 Hybrid` (light2xv turbo 12 steps / 30 alone, 0.7 MP+) | Hybrid | ![int8][badge-int8] | 19.6 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/PinkCherry%20v1.8%20Hybrid%20INT8%20-%20MinimaxH3%20-%20euler%2Bsimple%2C12steps%20with%20light2xv%20turbo%2C30steps%20alone%2C0.7MP%2B.safetensors) |
| `RedCraft A2A` | A2A | ![int8][badge-int8] | 19.5 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/RedCraft%20A2A%20INT8%20-%20MinimaxH3.safetensors) |
| `Singularity REF2VA Pruned v1.3` | Ref2VA | ![int8][badge-int8] | 19.5 GB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Checkpoints/resolve/main/Singularity%20REF2VA%20Pruned%20v1.3%20INT8%20-%20MinimaxH3.safetensors) |

#### All-in-One Starter Pack (EllaPriest45)

[EllaPriest45/MinimaxH3_base](https://huggingface.co/EllaPriest45/MinimaxH3_base) is a **single-download H3 starter bundle** (116 files, 122.8 GB) covering an entire working setup — INT8 ConvRot pruned FL2VA + Ref2VA transformers, GGUF text encoders, video/audio/TAE VAEs, the main Turbo LoRAs, 12 workflow JSONs and 57 zipped node packs, all prefixed by role. ⚠️ Civitai-backup provenance and mixed licensing; node ZIPs are snapshots (install from upstream repos for updates).

#### DenoMix (Deno2026)

**DenoMix** — merged pruned INT8 ConvRot Ref2VA (R2V) checkpoint: Singularity merged into stock H3, single file for `UNETLoader` / Load Diffusion Model. Default 896×512 → 1792×1024, 8+2 steps — [Deno2026](https://huggingface.co/Deno2026/MiniMax-H3-DenoMix). ⚠️ Needs a ComfyUI with pruned INT8 ConvRot support; ships two R2V workflows: [Turbo 8+2](#wf) (8-step low-res pass, ×2 latent upscale, 2-step refine) and a 16 GB tiled sampler. GPL-3.0-only workflow; model under the MiniMax H3 Community License.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| DenoMix R2V pruned INT8 v3 | ![int8][badge-int8] | 19.53 GB | [![][gh-Deno2026]](https://huggingface.co/Deno2026/MiniMax-H3-DenoMix/resolve/main/MiniMax-H3_DenoMix_ref2va_pruned_int8_v3.safetensors) |

#### Realism-Turbo-Remix (Coffmeteor)

**Realism-Turbo-Remix** — standalone INT8 merged checkpoint (no separate LoRA loading): MiniMax H3 + Singularity v1.3 + Ref2V Turbo v0.1 + Realism People + Better Human Motion, default 960×544 → 1632×928, 8+3 steps, trigger word `r34l1sm` — [Coffmeteor](https://huggingface.co/Coffmeteor/MiniMaxH3-Realism-Turbo-Remix) (Civitai mirror of model 3006411 / version 3411159). ⚠️ No-credit and no-different-license terms (`allowNoCredit: false`, `allowDifferentLicense: false`). MiniMax H3 Community License (Excludes EU/UK/US).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Realism-Turbo-Remix INT8 v10 | ![int8][badge-int8] | 19.53 GB | [![][gh-Coffmeteor]](https://huggingface.co/Coffmeteor/MiniMaxH3-Realism-Turbo-Remix/resolve/main/int8/minimaxh3RealismTurbo_v10INT8.safetensors) |

#### Slim packs (fkyyy)

**fkyyy slim packs** — ready folder layouts for ComfyUI (`diffusion_models` / `loras` / `text_encoders` / `vae`), each ≈44 GB: pruned INT8 ConvRot transformer + matching lightx2v Turbo LoRA + NVFP4 text encoder + both VAEs (— Comfy-Org FL2VA / Ref2VA, Kijai experimental) — [fkyyy](https://huggingface.co/fkyyy/MiniMax-H3-comfy-slim) / [fkyyy](https://huggingface.co/fkyyy/MiniMax-H3-comfy-r2v-slim). The NVFP4 text encoder does **not** need a Blackwell GPU; prefer `int8_convrot` on cu130, `fp8_scaled` only as a last resort. MiniMax H3 Community License.

| Pack | Base | Turbo LoRA | Size | Download |
| :--- | :--- | :---: | :---: | :--- |
| comfy-slim (FL2VA) | FL2VA pruned INT8 ConvRot | 8step v1.0 comfyui BF16 | 44.0 GB | [![][gh-fkyyy]](https://huggingface.co/fkyyy/MiniMax-H3-comfy-slim) |
| comfy-r2v-slim (Ref2VA) | Ref2VA pruned INT8 ConvRot | 8step v1.1 768p comfyui BF16 | 44.0 GB | [![][gh-fkyyy]](https://huggingface.co/fkyyy/MiniMax-H3-comfy-r2v-slim) |

#### VDN-H3 (Video DeltaNet)

**Video DeltaNet** — a hybrid-attention checkpoint that replaces quadratic long-range attention with a linear-attention branch plus two small LoRA adapters, so inference cost grows *linearly* with clip length; plugs in at inference without touching the backbone weights. The 8-step DMD stage (`stage-dmd-step-250`) runs near-lossless vs dense H3. Reference impl: [OpenVDN/vdn-minimax-h3](https://github.com/OpenVDN/vdn-minimax-h3) (Apache-2.0); weights under the MiniMax H3 Community License (excludes EU/UK/Korea/US).

* **[OpenVDN/vdn-minimax-h3](https://huggingface.co/OpenVDN/vdn-minimax-h3)** — reference weights (~82 GB): the MiniMax-H3 backbone plus two stages — `stage-b-step-2000` (linear branch + default adapter) and `stage-dmd-step-250` (8-step DMD).*
* **[t8star/Vdn-Minimax-H3-Comfy](https://huggingface.co/t8star/Vdn-Minimax-H3-Comfy)** — ComfyUI-ready VDN bundle: pruned and full FL2VA INT8 ConvRot transformers, an FP8 text encoder, both VAEs, the stage-dmd adapters and the linear branch. See the repo for the file list.*
* **[drbaph/vdn-minimax-h3-int8-convrot-comfyui](https://huggingface.co/drbaph/vdn-minimax-h3-int8-convrot-comfyui)** — pre-quantized `stage-dmd-step-250` INT8 ConvRot (Comfy Kitchen) for ComfyUI-VDN-H3; requires ComfyUI-VDN-H3 v1.3.0+.*
* **[Saganaki22/ComfyUI-VDN-H3](https://github.com/Saganaki22/ComfyUI-VDN-H3)** — native ComfyUI node (port of OpenVDN, not a fork) that applies the VDN hybrid-attention patches as runtime model patches. See the node table.*
* **[OpenVDN/vdn-minimax-h3-edge](https://huggingface.co/OpenVDN/vdn-minimax-h3-edge)** — prepared **FP8** package for [FreeVideo](https://github.com/FlashML-org/FreeVideo), with per-tensor and per-channel FP8 routes for Blackwell / RTX 50, Ada / RTX 40 and Ampere. The slim format **omits the original AdaLN projections** and ships the 8-step modulation tables as required assets — a modulation-changing LoRA or an unsupported schedule needs the pinned [historical revision](https://huggingface.co/OpenVDN/vdn-minimax-h3-edge/tree/4f16eb1066d96592b84be0de532069f5d69fcfa9). Ordinary attention/FF LoRAs are unaffected.*

#### Veda Sparse Attention (Miowtion)

**Veda** — a distilled **sparse-attention tile-score predictor** for MiniMax-H3 from the Miowtion project (ICML 2026, [arXiv 2605.30325](https://arxiv.org/abs/2605.30325)): per layer and head it scores 128-token key tiles and keeps only **10%**, so attention runs block-sparse instead of dense. It replaces attention block selection *only* — denoiser, schedule and VAE are untouched. Runtime path is [Veda-Sparse/Miowtion](https://github.com/veda-sparse/Miowtion) (there is no ComfyUI loader). **T2VA only**; preview status. ⚠️ The predictor file also carries its tile plans in `__metadata__` — predictor and plan must ship in the same file, a mismatched pairing is silent.


| Predictor | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| T2VA Veda 8-NFE · 600-step preview | ![fp8][badge-fp8] | 263 MB | [![][gh-Veda--Sparse]](https://huggingface.co/Veda-Sparse/Minimax-H3-T2VA-Veda-8NFE-600Step-Preview/resolve/main/minimax_h3_t2va_veda_8nfe_600step_preview_fp8.safetensors) |

#### TaoMate-H3 (Alibaba TaoLive, streaming)

**TaoMate-H3** — low-latency **streaming audio-video generation runtime** from the Alibaba TaoLive AIGC Team, built on MiniMax-H3 FL2VA: generates synchronized audio and video in small chunks, and supports continuous long-form generation at 480p/768p/1080p — clean KV cache + integrated audio guidance preserve identity, voice, and motion across prompt boundaries (one prompt per 5-second block via `--prompt-json`). Single-node inference on Linux + Hopper GPUs.

* **Model** — [TaoLiveAIGC/TaoMate-H3](https://huggingface.co/TaoMate-H3): step-3000 generator **EMA LoRA adapter** (2.31 GB) plus config/adapter JSONs. MiniMax H3 Community License (NOTICE applies). Base MiniMax-H3 FL2VA downloaded separately.*
* **Runtime** — [TaoLiveAIGC/TaoMate-H3](https://github.com/TaoLiveAIGC/TaoMate-H3) (Python, `pip install -e .`): PyTorch 2.8 + CUDA 12.8, vLLM 0.11.1, Hopper flash-attention; auto-downloads the adapter on first run.*
* **ComfyUI conversions** — [drbaph](https://huggingface.co/drbaph/MiniMax-H3-Turbo-Lora-ComfyUI) repacked the adapter as `minimax_h3_taomate_fl2va_3step_ema_comfyui.safetensors` (experimental, recommended 3/4-step sigma ladders — see Turbo), and [Kijai/MiniMax-H3_comfy](https://huggingface.co/Kijai/MiniMax-H3_comfy) hosts a resized `minimax_h3_taomate_3step_lora_avg_rank_19_bf16.safetensors`.*

#### Sparse MoE (Agnes-AI / Winnougan)

Token-level mixture-of-experts for H3 FL2VA blocks 15–34: one shared expert plus one of eight routed experts per token. [Agnes-AI](https://huggingface.co/Agnes-AI/Agnes-Video-H3-MoE) ships the composite package — `step-60.safetensors` is the router/LoRA, and `FL2VA/` alone runs the dense model. [Winnougan](https://huggingface.co/Winnougan/MiniMax-H3-MoE-Experts) ships prebuilt experts for the `h3-moe` ComfyUI node. ⚠️ Neither is a drop-in checkpoint: Agnes needs the reference DiffSynth loader, and each Winnougan expert is bound to the base it was built from.

| Component | Base | Size | Download |
| :--- | :--- | :---: | :--- |
| Router + LoRA · step-60 | Agnes composite | 620.5 MB | [![][gh-Agnes--AI]](https://huggingface.co/Agnes-AI/Agnes-Video-H3-MoE/resolve/main/step-60.safetensors) |
| Experts · FL2VA | FL2VA pruned int8 | 15.70 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-MoE-Experts/resolve/main/h3_moe_minimax_h3_fl2va_pruned_int8.safetensors) |
| Experts · Ref2VA | Ref2VA pruned int8 convrot | 15.70 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-MoE-Experts/resolve/main/h3_moe_minimax-h3_ref2va_pruned_int8_convrot.safetensors) |
| Experts · Sulphur3 + 10Eros-Max | merge int8 convrot | 15.70 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-MoE-Experts/resolve/main/h3_moe_Minimax-H3-Sulphur3-10Erosmax-Merge_int8_convrot.safetensors) |
| Experts · Singularity x 10Eros-Max PRISM | merge int8 | 15.70 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/MiniMax-H3-MoE-Experts/resolve/main/h3_moe_Minimax-h3_Singularity_x_10Eros-Max_PRISM_int8.safetensors) |

#### Rung-Omega (yeowon)

Ternary-quantized pruned FL2VA checkpoint bundled with the **TheoremFlow-Ω** runtime — [yeowon](https://huggingface.co/yeowon/MiniMax-H3-Rung-Omega). ⚠️ Not a drop-in `UNETLoader` model: it needs the bundled `src/register_comfyui_rung_omega.py` patch to ComfyUI's `comfy/quant_ops.py` and `comfy/ops.py`, plus `src/theoremflow_omega.py`.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| `minimax_h3_fl2va_pruned_rung_omega` | Ternary (Base-243) | 16.2 GB | [![][gh-yeowon]](https://huggingface.co/yeowon/MiniMax-H3-Rung-Omega/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_rung_omega.safetensors) |

#### Helio Ultra (HelioAI)

Compressed FL2VA checkpoint with a self-contained low-VRAM runtime; needs the upstream Qwen3-VL text encoder and H3 VAEs from Comfy-Org. ⚠️ Custom `.mmh3s` format and CLI runtime — not a ComfyUI drop-in; community licence excludes EU/UK/KR/US.

| Component | Format | Size | Download |
| :--- | :--- | :---: | :--- |
| FL2VA DiT | D4 lattice, 2.68 bpw | 6.28 GB | [![][gh-HelioAI]](https://huggingface.co/HelioAI/Helio-MiniMax-H3-Ultra/resolve/main/models/Helio-MiniMax-H3-Ultra-2.68bpw.mmh3s) |
| Few-step adapter · ConvRect | PEFT adapter | 3.5 MB | [![][gh-HelioAI]](https://huggingface.co/HelioAI/Helio-MiniMax-H3-Ultra/resolve/main/mmh3_compress/adapters/mmh3_fewstep_convrect.safetensors) |
| Few-step adapter · PDD4 | PEFT adapter | 15.8 MB | [![][gh-HelioAI]](https://huggingface.co/HelioAI/Helio-MiniMax-H3-Ultra/resolve/main/mmh3_compress/adapters/mmh3_fewstep_pdd4.safetensors) |

#### SparseRef15 Hybrid (Aki7777777)

FL2VA-based hybrid with sparse Ref2VA influence across 15 transformer blocks. ⚠️ Use FL2VA LoRAs, not Ref2V ones. [CivitAI](https://civitai.red/models/2900456).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| SparseRef15 · BF16 pruned | ![bf16][badge-bf16] | 37.54 GB | [![][badge-civitai]](https://civitai.red/models/2900456) |
| SparseRef15 · INT8 pruned | ![int8][badge-int8] | 19.53 GB | [![][badge-civitai]](https://civitai.red/models/2900456) |
| SparseRef15 · INT8 ConvRot pruned | ![int8][badge-int8] | 19.53 GB | [![][badge-civitai]](https://civitai.red/models/2900456) |
| SparseRef15 · Turbo partial-INT8 | ![int8][badge-int8] | 19.53 GB | [![][badge-civitai]](https://civitai.red/models/2900456) |
| SparseRef15 · W4A8 ConvRot | ![w4a8][badge-w4a8] | 11.68 GB | [![][badge-civitai]](https://civitai.red/models/2900456) |

#### H3 ErosLite (4lth3rego)

8-step Turbo NVFP4 checkpoint with BF16 edge blocks, sized for 16 GB GPUs; loads with the stock diffusion-model loader. ⚠️ NSFW. [CivitAI](https://civitai.red/models/3032433).

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| ErosLite v1.0 | ![nvfp4][badge-nvfp4] | 14.25 GB | [![][badge-civitai]](https://civitai.red/models/3032433) |

#### FL–Singularity (LastEpisode)

⚠️ Experimental FL / Singularity merge with reference and first/last-frame support. Two builds differ only in whose timestep conditioning they keep: v1 uses Singularity's, v2 uses stock FL's. [LastEpisode](https://huggingface.co/LastEpisode/MiniMax-H3-FL-Singularity-Experimental). MiniMax H3 Community License.

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| FL–Singularity MA50 v1 · sing-adaln | ![int8][badge-int8] | 19.53 GB | [![][gh-LastEpisode]](https://huggingface.co/LastEpisode/MiniMax-H3-FL-Singularity-Experimental/resolve/main/episode-h3-fl-singularity-ma50-v1-sing-adaln-int8.safetensors) |
| FL–Singularity MA50 v1 · sing-adaln | ![w6a8][badge-w6a8] | 15.60 GB | [![][gh-LastEpisode]](https://huggingface.co/LastEpisode/MiniMax-H3-FL-Singularity-Experimental/resolve/main/episode-h3-fl-singularity-ma50-v1-sing-adaln-w6a8.safetensors) |
| FL–Singularity MA50 v2 · fl-adaln | ![int8][badge-int8] | 19.53 GB | [![][gh-LastEpisode]](https://huggingface.co/LastEpisode/MiniMax-H3-FL-Singularity-Experimental/resolve/main/episode-h3-fl-singularity-ma50-v2-fl-adaln-int8.safetensors) |
| FL–Singularity MA50 v2 · fl-adaln | ![w6a8][badge-w6a8] | 15.60 GB | [![][gh-LastEpisode]](https://huggingface.co/LastEpisode/MiniMax-H3-FL-Singularity-Experimental/resolve/main/episode-h3-fl-singularity-ma50-v2-fl-adaln-w6a8.safetensors) |

#### Ultima Hybrid Turbo (OmegaWPN)

⚠️ **NSFW (adult content).** Pruned INT8 ConvRot hybrid with a Turbo bake, published as ready-to-load diffusion-model files. ([CivitAI](https://civitai.red/models/3047487))

| Checkpoint | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Ultima Hybrid Turbo · Level 99 | ![int8][badge-int8] | 19.5 GB | [![][badge-civitai]](https://civitai.red/models/3047487) |
| Ultima Hybrid Turbo · Level 120 | ![int8][badge-int8] | 19.5 GB | [![][badge-civitai]](https://civitai.red/models/3047487) |

#### Notes

* **Spectrallic/MiniMax-H3-PDMD-4step-int8-convrot** — pruned FL2VA and Ref2VA INT8 ConvRot with the 4-step PDMD LoRA merged in, so no LoRA loader is needed. ⚠️ PDMD was trained on the text-to-audio-video transformer and no Ref2VA results are published.*
* **t8star Ref2VA patchin HF 1.02** — experimental weight modification (not a quant): +2% on the 2×2 spatial HF patch in the video-input projection; weak gain reported, "oily/waxy" look not confirmed removed. [Repo](https://huggingface.co/t8star/minimax_h3_ref2va_patchin_hf102) (31.70 GB, INT8 ConvRot, listed in the Ref2VA table above with `*(patchin)*` label).*
* **coolthor/MiniMax-H3-pruned-NVFP4** — ⚠️ gated (auto) all-in-one Blackwell bundle around the pruned NVFP4 pair (mirrored in the unified tables above): Ultra-Heretic TE NVFP4, lightx2v 4-step turbo LoRAs, stock fp16/fp32 VAEs, the bundled [ComfyUI-CondCache](https://huggingface.co/coolthor/MiniMax-H3-pruned-NVFP4/tree/main/custom_nodes/ComfyUI-CondCache) node + LTX generic-refine conditioning cache, and LTX-hybrid-refine workflows. [Repo](https://huggingface.co/coolthor/MiniMax-H3-pruned-NVFP4)*
* **corechan/MiniMax_H3_Torchao018** — torchao quants for the native H3 WebUI/diffusers stack (not ComfyUI single-file, unofficial): NVFP4 transformers for FL2VA + Ref2VA (18.52 GB each) and an INT8 text encoder (25.74 GB). The text encoder is **split in two** — layers 0–50 for prompt encoding, layers 51–63 + `lm_head` (the prompt assistant / LLM tab) ship separately as `tail_int8` / `tail_nf4`; pick one. ⚠️ Version-locked: pickle-form torchao artifacts require torchao **0.18.x** (+ torch 2.11.0+cu128); NVFP4 needs Blackwell, `tail_nf4` needs `bitsandbytes`. VAE / audio VAE / tokenizer are **not** included. [Repo](https://huggingface.co/corechan/MiniMax_H3_Torchao018)*
* **DmitryDB/MiniMax-H3-INT8-Lean-ConvRot** is the same repo as **DmitryDB/MiniMax-H3-ComfyUI-Quants** (merged/rebranded by the author). Both names resolve to the same files.
* **DmitryDB/MiniMax-H3-INT8-Lean-ConvRot-Dynamic-Time-Separate-QKV** is the same repo as **DmitryDB/MiniMax-H3-DynTime-sQKV**. Both names resolve to the same files.
* **Winnougan/MiniMax-H3-INT4_Convrot_ComfyUI** also includes a matching quantized text encoder: [`qwen3vl_32b_minimax_h3-w4a8_convrot.safetensors`](https://huggingface.co/Winnougan/MiniMax-H3-INT4_Convrot_ComfyUI/resolve/main/qwen3vl_32b_minimax_h3-w4a8_convrot.safetensors).
* **koongrizzly/MiniMax_H3_int4_W4A8_ConvRot_Pruned** — low-VRAM bundle for the [MiniMax_H3_Standalone_app](https://github.com/Koongrizzly/MiniMax_H3_Standalone_app): byte-identical mirrors of Winnougan's three W4A8 ConvRot files (already listed above), a mixed FP16/FP32 video VAE, the stock FP32 audio VAE, plus two third-party hybrid ref2va checkpoints (berryber09, Aki7777777). [Repo](https://huggingface.co/koongrizzly/MiniMax_H3_int4_W4A8_ConvRot_Pruned)*
* **Kijai/MiniMax-H3-experimental** also includes an INT8 ConvRot video VAE: [`minimax_h3_video_vae_int8_convrot.safetensors`](https://huggingface.co/Kijai/MiniMax-H3-experimental/resolve/main/minimax_h3_video_vae_int8_convrot.safetensors) (2.95 GB). See [Components](#components).
* **unsloth/MiniMax-H3-FP8** ([repo](https://huggingface.co/unsloth/MiniMax-H3-FP8)) is Unsloth's pre-quantized **diffusers + torchao** line (not ComfyUI single-file): INT8, INT8-ConvRot and FP8 for **both** the `fl2va_pruned` and `ref2va_pruned` partitions (5 files, 18.86–18.87 GB each; the Ref2VA arm has no plain INT8). Prefer INT8 with `torch.compile`, FP8 without; the `-ConvRot` files store a Hadamard-rotated basis and need a rotating loader. ⚠️ **Partition trap:** the two partitions share the same state dict, so a keyframe checkpoint seeded into the reference workflow **loads cleanly, passes every metadata check and generates from the wrong weights rather than failing** — the `Ref2VA` in the filename is the only thing that distinguishes them. The repo also carries the matching INT8 ConvRot Qwen3-VL text encoder (25.28 GB).*
* **unsloth/MiniMax-H3-GGUF** also includes Qwen3-VL text encoder GGUFs (Q2_K_M 12.2 GB, Q4_K_M 17.0 GB) and now ships both VAEs (`vae/`, duplicated under `vae/official/`): video VAE fp16 (4.85 GB) + audio VAE fp32 (605 MB) — one download for denoiser + TE + VAE on the sd-cli / Unsloth stack (ComfyUI users still take VAEs from Comfy-Org).*
* **DmitryDB/MiniMax-H3-ComfyUI-Quants** also includes VAE files: Video VAE FP16 (4.85 GB) and Audio VAE FP32 (577 MB). See [Components](#components).
* **DiffSynth-Studio/MiniMax-H3-NF4** also includes TE, Video VAE, and Audio VAE NF4 quants. Requires [DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio); minimum 8 GB VRAM.
* **WaveCut/MiniMax-H3-OrbitQuant-W4A4** also includes quantized text encoder and FP32 VAE copies. Requires [ComfyUI-OrbitQuant](https://github.com/iamwavecut/ComfyUI-OrbitQuant/tree/feature/minimax-h3-comfyui) custom node. [Workflow JSON](https://huggingface.co/WaveCut/MiniMax-H3-OrbitQuant-W4A4/resolve/main/comfyui/workflows/MiniMax-H3-OrbitQuant-T2VA.json).
* **DeepBeepMeep/MiniMax-H3** is a community repack bundling both FL2VA and Ref2VA in every precision/pruning combination: full `bf16` (66.3 GB) and `int8_convrot` (34 GB); `pruned` `bf16` (41.4 GB) and `int8_convrot` (22.1 GB); and `pruned_rank8` `bf16` (40.3 GB) and `int8_convrot` (21.1 GB). Also ships VAEs (video `fp16` 5.21 GB, video `fp8mix` 2.79 GB, audio `fp32` 605 MB), a Qwen3-VL-32B text encoder (`nvfp4_awq` + `Q4_K_M` GGUF), and SeedVR2 upscaler checkpoints. **No license is stated** — clarify usage rights before redistributing. [Repo](https://huggingface.co/DeepBeepMeep/MiniMax-H3)*
<p id="text-encoder" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ Text Encoders

MiniMax-H3 uses the Qwen3-VL-32B model as its text/vision conditioning encoder.

### ▣ Comfy-Org Optimized Encoders

Official and optimized versions for ComfyUI, repackaged by [Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax-H3).

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `qwen3vl_32b_minimax_h3` | ![bf16][badge-bf16] | 47.97 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_bf16.safetensors) |
| `qwen3vl_32b_minimax_h3` | ![int8][badge-int8] | 25.28 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) |
| `qwen3vl_32b_minimax_h3` | ![nvfp4][badge-nvfp4] | 14.61 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |

### ▣ Abiray GGUF Text Encoder

GGUF quantized text encoder, bundled with the [Abiray/MiniMax-H3-GGUF](https://huggingface.co/Abiray/MiniMax-H3-GGUF) repository.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `qwen3vl_32b_minimax_h3` | ![Q4_K_M][badge-Q4_K_M] | 13.58 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/text_encoders/qwen3vl_32b_minimax_h3-Q4_K_M.gguf) |
| `qwen3vl_32b_minimax_h3` | ![int4][badge-int4] | 13.93 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4_convrot.safetensors) |
| `qwen3vl_32b_minimax_h3` | ![nvfp4][badge-nvfp4] | 25.28 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |

### ▣ Full-Precision Pruned Encoder (Felldude)

An FP32 build of the pruned H3 text encoder by [Felldude](https://huggingface.co/Felldude/QWEN_32B_Comfy_MinimaxH3_Pruned_FP32) — one 95.9 GB `model.safetensors` for maximum-fidelity conditioning on a large-VRAM box; most setups are better served by the INT8 / INT4 / GGUF encoders above.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `qwen3vl_32b_minimax_h3` · pruned | ![fp32][badge-fp32] | 95.9 GB | [![][gh-Felldude]](https://huggingface.co/Felldude/QWEN_32B_Comfy_MinimaxH3_Pruned_FP32/resolve/main/model.safetensors) |

### ▣ MXFP8 Text Encoder (intel-ai)

The same Intel auto-round **MXFP8** treatment applied to the Qwen3-VL text encoder, shipped in [intel-ai/MiniMax-H3-MXFP8-CT-AutoRound](https://huggingface.co/intel-ai/MiniMax-H3-MXFP8-CT-AutoRound) alongside the two quantized DiTs (see the [models tables](#quants)). Only the language-model linears are quantized; the vision tower, embeddings, norms and `lm_head` stay BF16. Diffusers-format, not a ComfyUI single-file.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `qwen3vl_32b_minimax_h3` · MXFP8 | ![mxfp8][badge-mxfp8] | 33.98 GB | [![][gh-intel-ai]](https://huggingface.co/intel-ai/MiniMax-H3-MXFP8-CT-AutoRound/resolve/main/FL2VA/text_encoder/model-00001-of-00007.safetensors) |

<p id="enc-heretic" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Qwen3-VL-32B Ultra-Heretic (Uncensored)

Built from [`llmfan46/Qwen3-VL-32B-Instruct-ultra-uncensored-heretic`](https://huggingface.co/llmfan46/Qwen3-VL-32B-Instruct-ultra-uncensored-heretic) by [ethanfel](https://huggingface.co/ethanfel). Includes a MiniMax-H3 conditioning encoder (language layers 0–49 + vision tower) and an optional prompt-enhancement tail (layers 50–63 + LM head). The "Heretic" lineage bypasses alignment/restriction layers in the text encoder so MiniMax-H3 receives the most faithful prompt embeddings.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `qwen3vl_32b_heretic` (conditioning encoder) | ![int8][badge-int8] | 24.55 GB | [![][gh-ethanfel]](https://huggingface.co/ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot/resolve/main/qwen3vl_32b_minimax_h3_ultra_uncensored_heretic_int8_convrot.safetensors) |
| `qwen3vl_32b_heretic` (generation tail 50–63) | ![int8][badge-int8] | 7.09 GB | [![][gh-ethanfel]](https://huggingface.co/ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot/resolve/main/qwen3vl_32b_minimax_h3_generation_tail_50_63_int8_convrot.safetensors) |
| `qwen3vl_32b_heretic` · NVFP4 (coolthor, gated) | ![nvfp4][badge-nvfp4] | 14.61 GB | [![][gh-coolthor]](https://huggingface.co/coolthor/MiniMax-H3-pruned-NVFP4/resolve/main/text_encoders/qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors) |

*The generation tail is loaded temporarily by the [ComfyUI-MiniMax-H3-Guide](https://github.com/ethanfel/ComfyUI-MiniMax-H3-Guide) node for prompt enhancement, then unloaded. Requires the connected standard MiniMax-H3 CLIP (layers 0–49).*

*A **text-encoder-side** LoRA also circulates for prompt writing: [RunningHubAI's `…qwen3vl32b__prompt_generation_overlay__polaris_r16_plus_heretic_v2`](https://huggingface.co/RunningHubAI/rh-minimax-h3-qwen3vl32b-prompt-generation-overlay-polaris-r16-plus-heretic-v2.safetensors-lora) (261 MB, rank 16) overlays a prompt-generation behavior on the Qwen3-VL-32B encoder, built on the Heretic v2 line — load it on the text encoder, not the DiT.*

<a id="enc-alt"></a>

### ▣ Alternative Encoder (Molmo2-8B, experimental)

[Molmo2-8B-Minimax-H3](https://huggingface.co/Alissonerdx/Molmo2-8B-Minimax-H3) by Alissonerdx — INT8 ConvRot Molmo2-8B plus a pilot projector into H3 conditioning, loaded as a `CLIP` by the [ComfyUI-Molmo2-H3](https://github.com/alisson-anjos/ComfyUI-Molmo2-H3) node. ⚠️ Not a drop-in `CLIPLoader` file — it needs its own runtime; the projector is a pilot with identity quality unvalidated. Apache-2.0.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `molmo2_8b_int8_convrot` | ![int8][badge-int8] | 8.65 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Molmo2-8B-Minimax-H3/resolve/main/molmo2_8b_int8_convrot.safetensors) |
| `molmo2-8b-h3-tap24-phaseb-pilot` · projector | ![fp16][badge-fp16] | 328 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Molmo2-8B-Minimax-H3/resolve/main/projections/molmo2-8b-h3-tap24-phaseb-pilot.safetensors) |

<a id="enc-qwen35"></a>

### ▣ Alternative Encoder (Qwen3.5-9B, experimental)

[Qwen3.5-9B-Minimax-H3](https://huggingface.co/Alissonerdx/Qwen3.5-9B-Minimax-H3) by Alissonerdx — Qwen3.5-9B as a multimodal conditioning encoder for H3 Ref2VA through a projection and alignment LoRA. ⚠️ Not a drop-in `CLIPLoader` file — it needs the [ComfyUI-Qwen3.5-H3](https://github.com/alisson-anjos/ComfyUI-Qwen3.5-H3) node (v0.2.6+); `experimental/` holds in-progress checkpoints. Apache-2.0.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| `qwen3.5_9b_projection` | ![fp32][badge-fp32] | 368.1 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Qwen3.5-9B-Minimax-H3/resolve/main/minimax_h3_qwen3.5_9b_projection.safetensors) |
| `qwen3.5_9b_lora` | ![bf16][badge-bf16] | 14.6 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Qwen3.5-9B-Minimax-H3/resolve/main/minimax_h3_qwen3.5_9b_lora.safetensors) |

<a id="enc-tepk"></a>

### ▣ Plato's Key Encoders (TE-PK, experimental)

[TE-PK-Minimax-H3](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3) by Alissonerdx — Plato's Key projections and encoder LoRAs that map Qwen4 / Gemma4 / Qwen3.5 / Inkling-2 text encoders into H3 conditioning; vision variants also project reference images. ⚠️ Not drop-in `CLIPLoader` files — needs [ComfyUI-H3-Text-Encoders](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders) v0.11.2+. Apache-2.0.

| Model Name | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| `qwen4_35b_a3b_w4a8` · full encoder | ![w4a8][badge-w4a8] | 42.01 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/text_encoders/qwen4_35b_a3b_w4a8_gptq.safetensors) |
| `gemma4_31b_it` · full encoder | ![bf16][badge-bf16] | 58.28 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/text_encoders/gemma4_31b_it_bf16.safetensors) |
| `qwen4 pk_lora` · text adapter | ![fp16][badge-fp16] | 236.6 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/Qwen4/minimax_h3_32b_pk_lora_qwen4_35b_a3b_w4a8.safetensors) |
| `gemma4_31b pk_lora` · text adapter | ![fp16][badge-fp16] | 729.7 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/gemma4/minimax_h3_32b_pk_lora_gemma4_31b.safetensors) |

<p id="components" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ Separated Components

Separated VAE files for MiniMax-H3. The video VAE and audio VAE are required for all generation workflows.

<a id="components-vae"></a>

### ▣ VAE (Video & Audio)

| Component | Source | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :--- |
| Video VAE | ![Comfy-Org][gh-Comfy--Org] | ![fp16][badge-fp16] | 4.85 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors) |
| Audio VAE | ![Comfy-Org][gh-Comfy--Org] | ![fp32][badge-fp32] | 577 MB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |
| Video VAE | ![dummy9996][gh-dummy9996] | ![fp8][badge-fp8] | 2.60 GB | [![][gh-dummy9996]](https://huggingface.co/dummy9996/minimax_h3_vae_fp8/resolve/main/minimax_h3_video_vae_fp8mix.safetensors) |
| Audio VAE | ![dummy9996][gh-dummy9996] | ![bf16][badge-bf16] | 289 MB | [![][gh-dummy9996]](https://huggingface.co/dummy9996/minimax_h3_vae_fp8/resolve/main/minimax_h3_audio_vae_bf16.safetensors) |
| Video VAE | ![dully3865][gh-dully3865] | ![fp16][badge-fp16] | 4.85 GB | [![][gh-dully3865]](https://huggingface.co/dully3865/Minimax_H3_seamless_anime_VAE/resolve/main/minimax_h3_video_vae_dully_seamless_v1_fp16.safetensors) |
| Video VAE | ![dully3865][gh-dully3865] | ![int8][badge-int8] | 2.60 GB | [![][gh-dully3865]](https://huggingface.co/dully3865/Minimax_H3_seamless_anime_VAE/resolve/main/minimax_h3_video_vae_dully_seamless_v1_int8convrot.safetensors) |
| CrispVAE enc+dec | ![indhic-ai][gh-indhic--ai] | ![int8][badge-int8] | 2.23 GB | [![][gh-indhic--ai]](https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE/resolve/main/minimax_h3_crispvae_enc_int8_convrot.safetensors) |
| CrispVAE enc+dec | ![indhic-ai][gh-indhic--ai] | ![bf16][badge-bf16] | 3.73 GB | [![][gh-indhic--ai]](https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE/resolve/main/minimax_h3_crispvae_enc_bf16.safetensors) |
| CrispVAE decoder | ![indhic-ai][gh-indhic--ai] | ![int8][badge-int8] | 1.56 GB | [![][gh-indhic--ai]](https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE/resolve/main/minimax_h3_crispvae_int8_convrot.safetensors) |
| CrispVAE decoder | ![indhic-ai][gh-indhic--ai] | ![bf16][badge-bf16] | 3.05 GB | [![][gh-indhic--ai]](https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE/resolve/main/minimax_h3_crispvae_bf16.safetensors) |

*FP8-mixed quantized VAE set by [dummy9996](https://huggingface.co/dummy9996/minimax_h3_vae_fp8) — smaller video VAE (2.60 GB, fp8) and audio VAE (289 MB, bf16) for low-VRAM workflows.*

*TensorRT/ONNX VAE builds by [lihaoyun6](https://huggingface.co/lihaoyun6/MiniMax-H3-VAE-ONNX) — compile the ONNX encoder (344 MB) and decoder (4.5 GB, or a 1.2 GB `w4a16_awq` variant for <12 GB VRAM) into TensorRT engines via the [ComfyUI-H3VAE_TRT](https://github.com/lihaoyun6/ComfyUI-H3VAE_TRT) node.

*■ **Light video VAE decoder** by [corechan](https://huggingface.co/corechan/MiniMax-H3-LightVAE) — a converted copy of **LynnReal-Omni**'s distilled decoder, which decodes ordinary H3 latents with **26 transformer blocks instead of 36**. Ships as a diffusers-key fp16 safetensors (3.26 GB) **and** an ONNX tile for TensorRT. ⚠️ **Not a drop-in ComfyUI swap** — it is *decoder-only*: truncate `vae.decoder.transformer_blocks` to the first 26 and `load_state_dict(..., strict=False)`; the encoder, latent space and temporal structure are stock H3.
*■ **LightVAE (lightx2v / ModelTC)** — [lightx2v/LightVAE](https://huggingface.co/lightx2v/LightVAE) ([paper](https://github.com/ModelTC/LightVAE), Apache-2.0) is a *proper* temporal-low-rank + block-pruned video autoencoder, multi-backbone (Wan2.1, Wan2.2, MiniMax-H3), each in **Lite** (pruned, faster) and **Pro** (original depth). For H3 that means the **Lite decoder (3.25 GB)** and an optional **Lite encoder (406 MB)** — the first H3 encoder replacement in the list. ⚠️ **The `-comfy.safetensors` files need the `Load LightVAE (TLR)` custom node from [ModelTC/LightVAE](https://github.com/ModelTC/LightVAE)** — loading them with stock `VAELoader` fails. **Keep the H3 audio VAE untouched.** No H3 reconstruction benchmark is published.*

*■ **dully3865 anime VAE** ([repo](https://huggingface.co/dully3865/Minimax_H3_seamless_anime_VAE)) — drop-in replacement for the stock fp16 video VAE (identical key set): fine-tuned for 2D/anime expressiveness, removes the 16×16 and 256×256 grid artifacts, sharper edges, fixes flushed anime skin tones. Ships a TensorRT/ONNX decoder (4.53 GB external data). ⚠ï¸ The ONNX build keeps the last frame instead of frame 3 for single-frame decode (≈ − 15 dB) — same as the stock VAE. MiniMax H3 Community License.*

*■ **CrispVAE** ([indhic-ai](https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE)) — 24-layer Sol-H3-VAE-based decoder with a clip-wide content anchor and a detail head; faster than the stock decoder and crisper on raw latents. ⚠️ Use the [Load MiniMax-H3 CrispVAE](https://github.com/dheeai/ComfyUI-H3-CrispVAE) node — stock Load VAE silently skips the anchor and detail heads. Decoder-only files cannot encode. MiniMax H3 Community License (excludes EU/UK/KR/US).*

<p id="tae" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Tiny Autoencoder (TAE)

Tiny 2D VAE for fast H3 previews by [Kijai](https://huggingface.co/Kijai/MiniMax-H3-TAE) — beats latent2rgb. Currently only works with the `ModelPreviewOverride` node in [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes).

| Component | Size | Download |
| :--- | :---: | :--- |
| TAE (preview VAE) | 9 MB | [![][gh-Kijai]](https://huggingface.co/Kijai/MiniMax-H3-TAE/resolve/main/vae_approx/taeh3.safetensors) |
| TAEH3 (temporal preview) | 21.7 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/vae_approx/taeh3.safetensors) |

*Temporal TAEH3 copy (madebyollin, MIT) for ComfyUI's native previewer (`--preview-method taesd`); ⚠️ not the same file as the 2D TAEH3 above — same filename, different architecture, and core ComfyUI fails with the 2D one.*

### ▣ Image VAE (Mamad8)

Experimental image-specialized MiniMax H3 VAE that decodes a single temporal latent (`T=1`) into one image. Merged H3 VAE checkpoint — no custom node required. **For image workflows only**; the image-tuned decoder materially regresses multi-frame video reconstruction, so keep the original H3 VAE for video.

| Component | Size | Download |
| :--- | :---: | :--- |
| Single-image VAE (step 1597) | 4.85 GB | [![][gh-Mamad8]](https://huggingface.co/Mamad8/MiniMax-H3-Image-VAE/resolve/main/minimax_h3_t1_image_vae_step1597.safetensors) |

<p id="cliproj" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Clip Projection (ClipProj + Conditioning)

Learned linear projections to condition H3 from a smaller text encoder — swap the large Qwen3-VL-32B for a 4B/8B one (text-encoder VRAM ~15.7 GB → 4.5 GB, no change to the diffusion model, VAE, or sampler); H3 Control identity/zero matrices provide a no-control baseline. fp16, MIT-licensed. Requires the [ComfyUI-ClipProj](https://github.com/nicolab28/ComfyUI-ClipProj) node; place files in `ComfyUI/models/clip_projections/`. Full variant matrix (4B/8B × base/MLP/celeb/celeb-MLP): [repo](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3).

| Variant | Encoder | Size | Download |
| :--- | :---: | :---: | :--- |
| ClipProj (base) | Qwen3-VL 4B | 52.5 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-4b-ClipProj.safetensors) |
| ClipProj (MLP) | Qwen3-VL 4B | 304 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-4b-ClipProj-mlp.safetensors) |
| ClipProj (celeb) | Qwen3-VL 4B | 52.5 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-4b-ClipProj-celeb.safetensors) |
| ClipProj (celeb-MLP) | Qwen3-VL 4B | 304 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-4b-ClipProj-celeb-mlp.safetensors) |
| ClipProj (base) | Qwen3-VL 8B | 84 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-8b-ClipProj.safetensors) |
| ClipProj (MLP) | Qwen3-VL 8B | 386 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-8b-ClipProj-mlp.safetensors) |
| ClipProj (celeb) | Qwen3-VL 8B | 84 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-8b-ClipProj-celeb.safetensors) |
| ClipProj (celeb-MLP) | Qwen3-VL 8B | 386 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-8b-ClipProj-celeb-mlp.safetensors) |
| H3 Control Identity | — | 52.5 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-ClipProj-control-identity.safetensors) |
| H3 Control Zero | — | 52.5 MB | [![][gh-NicoLab28]](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/resolve/main/mmh3-ClipProj-control-zero.safetensors) |

**Older `h3_*` filenames** (with `tap24` / `CONDPROJ` / `int8convrot` suffixes) have moved to [`obsolete/`](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3/tree/main/obsolete) — canonical names are now `mmh3-*-ClipProj*.safetensors`.

<p id="refpatch" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Ref Patch (lihaoyun6)

`fl2va` → `ref2va` behavior patch by [lihaoyun6](https://huggingface.co/lihaoyun6/MiniMax-H3-Ref-Patch) — lets the lighter FL2VA checkpoint partially mimic Ref2VA output quality. Requires the [ComfyUI-MiniMaxH3_Ref-Patch](https://github.com/lihaoyun6/ComfyUI-MiniMaxH3_Ref-Patch) node to load. Apache-2.0.

| Component | Size | Download |
| :--- | :---: | :--- |
| Ref Patch | 148 MB | [![][gh-lihaoyun6]](https://huggingface.co/lihaoyun6/MiniMax-H3-Ref-Patch) |

<p id="lupid" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Latent Upscaler (LBH-123-AI)

Neural latent-space upscaler for MiniMax H3 video generation by [LBH-123-AI](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler) — works directly on H3's 24-channel VAE latents to upscale spatial resolution (H×W) while preserving the time dimension, skipping the VAE decode → pixel-upscale → encode round-trip. 3D-convolution backbone (2D and 3D node variants), Apache-2.0. Pairs with the [ComfyUI_Minimax_h3_latent_Upscaler](https://github.com/LBH-123-AI/ComfyUI_Minimax_h3_latent_Upscaler) node. ⚠️ Saves **time, not VRAM** — the refine pass still runs at target resolution. [Asirus](https://huggingface.co/Asirus/Minimax-H3-Latent-Upscaler-BF16-MAXQUALITY) also ships a **BF16 Conservative v5** requantization, two FP16 **NEXORA** fine-tunes and stock FP16 / FP32 copies. Alissonerdx ships an **LMS v0.1** fine-tune (fp16; an fp32 copy lives in `experiments/`).

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Latent Upscaler v1 | ![bf16][badge-bf16] | 691 MB | [![][gh-LBH-123-AI]](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors) |
| Latent Upscaler v1 | ![fp16][badge-fp16] | 691 MB | [![][gh-LBH-123-AI]](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors) |
| Latent Upscaler v1 | ![fp32][badge-fp32] | 1.38 GB | [![][gh-LBH-123-AI]](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_fp32.pth) |
| BF16 Conservative v5 | ![bf16][badge-bf16] | 691 MB | [![][gh-Asirus]](https://huggingface.co/Asirus/Minimax-H3-Latent-Upscaler-BF16-MAXQUALITY/resolve/main/minimax_h3_bf16_CONSERVATIVE_v5.safetensors) |
| NEXORA FP16 · 400 steps | ![fp16][badge-fp16] | 691 MB | [![][gh-Asirus]](https://huggingface.co/Asirus/Minimax-H3-Latent-Upscaler-BF16-MAXQUALITY/resolve/main/Minimax_h3_NEXORA_LatentUpscaler_FP16_Steps400.safetensors) |
| NEXORA FP16 · 6056 steps | ![fp16][badge-fp16] | 691 MB | [![][gh-Asirus]](https://huggingface.co/Asirus/Minimax-H3-Latent-Upscaler-BF16-MAXQUALITY/resolve/main/Minimax_h3_NEXORA_LatentUpscaler_FP16_Steps6056.safetensors) |
| LMS Upscaler v0.1 | ![fp16][badge-fp16] | 658.6 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/latent_upscaler/h3_upscaler_lms_v0.1.safetensors) |

<p id="tupscaler" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Temporal Latent Upscaler (HyRo34)

Single-pass 4x temporal latent upscaler for H3 that repairs fast-motion smear and ghosting in latent space; V3 adds motion-warped alignment and 16:9 / 9:16 / 1:1 training. Pairs with the [H3 Temporal Latent Upscaler](https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler) node pack (`v3.0`, six workflows). CC BY-NC 4.0.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Temporal Upscaler 4x · V3 | ![bf16][badge-bf16] | 660.6 MB | [![][gh-BobMcoy]](https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x/resolve/main/minimax_h3_temporal_upscaler_4x_desmear_v3_bf16.safetensors) |
| Temporal Upscaler 4x · V3-B RF (exp) | ![bf16][badge-bf16] | 704.5 MB | [![][gh-BobMcoy]](https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x/resolve/main/minimax_h3_temporal_upscaler_4x_desmear_v3b_rf_exp_bf16.safetensors) |
| Temporal Upscaler 4x · V2 | ![bf16][badge-bf16] | 659.0 MB | [![][gh-BobMcoy]](https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x/resolve/main/minimax_h3_temporal_upscaler_4x_desmear_v2_bf16.safetensors) |
| Temporal Upscaler 4x · V1 | ![bf16][badge-bf16] | 658.6 MB | [![][gh-BobMcoy]](https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x/resolve/main/minimax_h3_temporal_upscaler_4x_desmear_v1_bf16.safetensors) |

<p id="controlnet" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Fun-ControlNet Union 2.0 (alibaba-pai)

Control branch for MiniMax-H3 from Alibaba PAI's [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun) line, by [alibaba-pai](https://huggingface.co/alibaba-pai/MiniMax-H3-Fun-Controlnet-Union-2.0). Loaded **on top of** the base H3 transformer — the checkpoint holds only the control branch (`control_proj_in` + 10 control blocks, ≈13.5 GB) and is not a standalone model.

**What 2.0 changes vs v1:** 8 control conditions instead of 5 (adds **Scribble, Layout, Gray**), a denser injection schedule (10 control blocks at layers `0, 5, 10, …, 45` instead of 5), and a `post_norm` inpaint recipe. `control_in_dim = 49` (latent + masked latent + mask) so the same branch does both control and inpainting; guidance-distilled (`guidance_scale = 1.0`).

> ⚠️ **A v1 config against this checkpoint fails silently.** With the old `minimax_h3_control.yaml` (5 blocks) only half the branch is built and `load_state_dict(strict=False)` drops `control_blocks.5~9` as unexpected keys — outputs are wrong with no error. Always use `minimax_h3_control_inpaint_post_norm.yaml`.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| ControlNet-Union-2.0 branch | ![fp32][badge-fp32] | 12.6 GB | [![][gh-alibaba-pai]](https://huggingface.co/alibaba-pai/MiniMax-H3-Fun-Controlnet-Union-2.0/resolve/main/MiniMax-H3-Fun-Controlnet-Union-2.0.safetensors) |

*MiniMax H3 Community License Agreement; 8 control conditions plus video inpainting, one checkpoint. V2V control workflows (openpose/canny/depth) in javawock7618's INT8 pack wire this branch in.*

<p id="mpeg" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Mixed-Resolution Maps (MPEG-Diffusion)

Research weights for two-track mixed-resolution H3 sampling: most of the frame renders at half resolution while a chosen region keeps full-resolution detail. ⚠️ Needs the companion [mpeg-diffusion](https://github.com/scrya-com/mpeg-diffusion) sampler — not a drop-in diffusion model, and the matching LoRA is not published. MiniMax H3 Community License; use and redistribution excluded in the EU, UK, KR and US. ([repo](https://huggingface.co/johndpope/MiniMax-H3-MPEG-Diffusion))

| Component | Size | Download |
| :--- | :---: | :--- |
| K/V up-maps | 31.3 MB | [![][gh-johndpope]](https://huggingface.co/johndpope/MiniMax-H3-MPEG-Diffusion/resolve/main/kv_maps/up_maps_tt.safetensors) |
| Region head v3 | 21.3 kB | [![][gh-johndpope]](https://huggingface.co/johndpope/MiniMax-H3-MPEG-Diffusion/resolve/main/region_head_v3/region_head_tt.safetensors) |
| Region head (self-selected) | 21.3 kB | [![][gh-johndpope]](https://huggingface.co/johndpope/MiniMax-H3-MPEG-Diffusion/resolve/main/region_head/region_head_tt.safetensors) |

<p id="lora" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ LoRA

LoRA adapters for MiniMax-H3, organized by type. Trigger words live in the description; a red **NSFW** badge marks adult content.

### ▣ All LoRAs

| Name | Type | Description | Size | Download |
| :--- | :---: | :--- | :---: | :---: |
| Homelander | ![Character][ltype-character] | Homelander (The Boys) character LoRA; trigger `HeroHomelander`. Experimental. | 296 MB | [![][gh-ssjenforcer191]](https://huggingface.co/ssjenforcer191/Homelander_Minimax_H3_experimental) |
| Mila Kunis | ![Character][ltype-character] | Playtime-AI celebrity series (v1.70). | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Mila_Kunis) |
| Sydney Sweeney | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Sydney_Sweeney) |
| Salma Hayek | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Salma_Hayek) |
| Jennifer Connelly | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Jennifer_Connelly) |
| Margot Robbie | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Margot_Robbie) |
| Zendaya | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Zendaya) |
| Dolly Parton | ![Character][ltype-character] | Playtime-AI series (v1.1). | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Dolly_Parton) |
| Sadie Sink | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Sadie_S) |
| Anya Taylor-Joy | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Anya_Taylor_Joy) |
| Megan Fox | ![Character][ltype-character] | Playtime-AI series (v1.1). | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Megan_Fox) |
| Ariana Grande | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Ariana_Grande) |
| Kiernan Shipka | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Kiernan_Shipka) |
| Millie Bobby Brown | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Millie_Bobby_Brown) |
| Milly Alcock | ![Character][ltype-character] | Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Milly_Alcock) |
| The Dude | ![Character][ltype-character] | Jeff Bridges as "The Dude" (The Big Lebowski); Playtime-AI series. | 155 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-The_Dude-Jeff_Bridges) |
| Ricky Gervais | ![Character][ltype-character] | Playtime-AI series. | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Ricky_Gervais) |
| Sasha Grey | ![Character][ltype-character] | Playtime-AI series. | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Sasha_Grey) |
| Betty Gilpin | ![Character][ltype-character] | Playtime-AI series. | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Betty_Gilpin) |
| Alan Rickman | ![Character][ltype-character] | Playtime-AI series (v1.1). | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Alan_Rickman) |
| Mia Goth | ![Character][ltype-character] | Playtime-AI series. | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Mia_Goth) |
| Ace Ventura | ![Character][ltype-character] | Jim Carrey's Ace Ventura; Playtime-AI series. | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Ace_Ventura) |
| PinkFluffyBunny | ![Style][ltype-style] | Whimsical pink-bunny style; strongest at 0.5 on the pruned int8 build. Alpha quality. | 2.31 GB | [![][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkFluffyBunny-MiniMax-H3) |
| PinkCherry | ![Style][ltype-style] | Furry-rabbit / rainbow / cherry-blossom style baked into merged full checkpoints (beta 0.6, v1 final). | 19.53–61.7 GB | [![][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_MiniMax-H3) |
| NaughtyTimes | ![Style][ltype-style] ![NSFW][ltype-nsfw] | NSFW style for FL2VA; use the unpruned build — the pruned variant is noticeably weaker. | 568 MB · 1.15 GB | [![][gh-SexGod1979]](https://huggingface.co/SexGod1979/NaughtyTimes_MiniMax-H3) |
| AfterMidnight | ![Style][ltype-style] ![NSFW][ltype-nsfw] | Ref2VA NSFW family — `sexytime` v1–v1.2 and `softer` v1 variants; byte-identical [sasimi](https://huggingface.co/sasimi/AfterMidnight-MiniMax-H3-NSFW) mirror. | 1.11 GB | [![][gh-SexGod1979]](https://huggingface.co/SexGod1979/AfterMidnight-MiniMax-H3-NSFW) |
| B / Spicy / V | ![Style][ltype-style] | Three undocumented style LoRAs; no card — use at own discretion. | 310 MB each | [![][gh-DIE2025]](https://huggingface.co/DIE2025/MiniMaxH3Loras) |
| vh5tape | ![Style][ltype-style] | VHS / analog 1980s retro look; `-comfyui` variant included. | 131 MB | [![][gh-KennethFal]](https://huggingface.co/KennethFal/vh5tape-vhs-lora-minimax-h3) |
| 16Bit Pixel | ![Style][ltype-style] | SNES-era 16-bit pixel-animation style. Raw weights here; the author's supported path is the fal.ai endpoint. | 125 MB | [![][gh-KennethFal]](https://huggingface.co/KennethFal/16bit-pixel-lora-minimax-h3) |
| 1980s Horror Movies v2 | ![Style][ltype-style] | VHS-era 1980s horror-film look; Civitai mirror of model 1592586. **v2** drops v1's trigger (`instance_prompt: null`). | 296 MB | [![][gh-neph1]](https://huggingface.co/neph1/1980s_horror_movies_lora_minimax_h3_v2/resolve/main/1980s_horror_2_h3_185.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/1980s-horror-movies-lora/1980s_horror_2_h3_185.safetensors) |
| 1950s Sci-Fi | ![Style][ltype-style] | 1950s sci-fi / retro B-movie look; Civitai mirror, no trigger word. | 296 MB | [![][gh-neph1]](https://huggingface.co/neph1/1950sScifiMinimaxH3) |
| 1980s Sci-Fi Movies | ![Style][ltype-style] | 1980s sci-fi film look, companion to `1980s Horror Movies`; Civitai mirror (model 1802714), no trigger word. | 296 MB | [![][gh-neph1]](https://huggingface.co/neph1/1980s_scifi_movies_minimax_h3) |
| 1950s Western Movies | ![Style][ltype-style] | 1950s western-film look; Civitai mirror (model 1925404), no trigger word. | 296 MB | [![][gh-neph1]](https://huggingface.co/neph1/1950s_western_movies_h3) |
| 1970s Blaxploitation | ![Style][ltype-style] | 1970s blaxploitation-film look; Civitai mirror (model 1374902), no trigger word. | 296 MB | [![][gh-neph1]](https://huggingface.co/neph1/1970s_blaxploitation_movies_minimax_h3) |
| 1980s Fantasy Movies | ![Style][ltype-style] | 1980s fantasy-film look; Civitai mirror (model 1386261), no trigger word. | 296 MB | [![][gh-neph1]](https://huggingface.co/neph1/1980s_fantasy_movies_minimax_h3) |
| Rough 2D Cartoon Illustration | ![Style][ltype-style] | Experimental rough 2D cartoon illustration — free-flow motion, hand-drawn line quality. Trigger `rough 2D cartoon illustration`. May produce artifacts. | 71 MB each | [![][gh-prithivMLmods]](https://huggingface.co/prithivMLmods/MiniMax-H3-Rough-2D-Cartoon-Illustration) |
| Anime 2 Realism | ![Style][ltype-style] | Ref2VA anime-to-live-action conversion; preserves subject, pose, composition and palette. Trigger `LumiReal`. | 296 MB | [![][gh-LiseTY]](https://huggingface.co/LiseTY/Minimax-H3-ref2v_Anime_2_Realism) |
| Real 2 Anime | ![Style][ltype-style] | Ref2VA real→anime conversion — the inverse of `Anime 2 Realism`. Trigger `r2anime style` leads the prompt; live adapter on the `minimax_h3_ref2va` weights, never merged. Strength 1.0 (1.25–1.5 if the style lags; above 2.0 identity drifts). | 148 MB | [![][gh-akhaliq]](https://huggingface.co/akhaliq/Minimax-H3-ref2v_Real_2_Anime/resolve/main/h3_r2anime_v1.safetensors) |
| Image Restyle | ![Style][ltype-style] | Content-preserving image restyle; four ComfyUI builds and two diffusers builds. ⚠️ Weights only; inference code unpublished, no trigger or strength documented. Apache-2.0. | 284 MB · 317 MB | [![][gh-witcherderivia]](https://huggingface.co/witcherderivia/minimax-h3-image-restyle) |
| 3D Animation Style | ![Style][ltype-style] | 3D-animation look; trigger `3dsrx`; works for T2V and carries into I2V. | 284 MB | [![][gh-SOLRICKS]](https://huggingface.co/SOLRICKS/3D-Animation-Style-MiniMax-H3) |
| Facial Realism CloseUp | ![Style][ltype-style] | Face realism for close-up portraits. | 75 MB | [![][gh-prithivMLmods]](https://huggingface.co/prithivMLmods/MiniMax-H3-Facial-Realism-CloseUp) |
| Realism People | ![Style][ltype-style] | Natural-looking people in everyday scenarios. | 125 MB | [![][gh-fal]](https://huggingface.co/fal/research-mini-max-h3-realism-people-lora) ┊ [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-realism-people-t2v-i2v-r2v-b-lora/resolve/main/minimax-h3-realism-people-t2v-i2v-r2v_B.safetensors) |
| Cinematic Realism | ![Style][ltype-style] | Cinematic photographic look (V0.1); ships a Chinese prompt-preset JSON. No model card. | 309 MB | [![][gh-orangesouth]](https://huggingface.co/orangesouth/MinimaxH3CinematicRealism) |
| Looping Sketch Anime | ![Style][ltype-style] | Hand-drawn 2D outlines, flat colors, white outline; strength 0.75–1.25 — pair with a Turbo LoRA for higher strength. | 569 MB | [![][gh-Inner--Reflections]](https://huggingface.co/Inner-Reflections/MiniMax-H3-Looping-Sketch-Anime) |
| STUDIO 1939 | ![Style][ltype-style] | Golden-age hand-painted animation — `light` painterly / `strong` full-cel builds. Trigger `gulliv3r,` at prompt start; 1.0 for the full look, 0.4–0.8 blended. | 65.6 MB · 262 MB | [![][gh-suryatmodulus]](https://huggingface.co/suryatmodulus/studio-1939-old-animation-lora-minimax-h3) |
| Insta / TikTok Aesthetics | ![Style][ltype-style] | Polished social-media look — skin smoothing, vibrant grade, trendy framing. | 310 MB | [![][gh-vpakarinen]](https://huggingface.co/vpakarinen/insta-tiktok-aesthetics-h3-lora) |
| Singularity (extract) | ![Style][ltype-style] | Unofficial LoRA extract of WarmBloodAban's [Singularity](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity) checkpoint; intense — use ≤0.5. TenStrip defers to an official release. | 625 MB · 1.19 GB | [![][gh-TenStrip]](https://huggingface.co/TenStrip/Minimax-h3_Singularity-Lora) ┊ [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-singularity-64-fro95-lora/resolve/main/Minimax-h3_Singularity_64-fro95_lora.safetensors) |
| Singularity V2 style | ![Style][ltype-style] | Singularity V2 style LoRA (average rank 351); RunningHub mirror. | 3.07 GB | [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-singularity-v2-lora-avg-rank-351-bf16.safetensors-lora/resolve/main/minimax_h3_singularity_v2_lora_avg_rank_351_bf16.safetensors) |
| Singularity V3 LoRA | ![Style][ltype-style] | Singularity V3 training as LoRAs for existing H3 transformers; strength 1.0, tested on Comfy-Org INT8. | 22.8–591.6 MB | [![][gh-WAS]](https://huggingface.co/WAS/Minimax-h3_Singularity_v3_lora) |
| Claymation Style | ![Style][ltype-style] | Hand-sculpted plasticine / stop-motion look. Trigger `claymation`; **0.8–1.0**; live adapter on `minimax_h3_fl2va_pruned_int8_convrot`, never merged. ⚠️ Trained on stills — the look transfers, stop-motion cadence does not. | 148 MB | [![][gh-akhaliq]](https://huggingface.co/akhaliq/MiniMax-H3-Claymation-Style-LoRA) |
| 2D Anime Style | ![Style][ltype-style] | Flat **2D anime cel-shading** — clean line art, vibrant colour. Trigger `2danime`; **0.8–1.0**; live adapter on `minimax_h3_fl2va_pruned_int8_convrot`, never merged. ⚠️ Wallpaper-derived — scenery transfers, faces and anime motion do not. | 148 MB | [![][gh-akhaliq]](https://huggingface.co/akhaliq/MiniMax-H3-Anime-2D-Style-LoRA) |
| PixelTune v3 | ![Style][ltype-style] | Pixel-art LoRA for **4× nearest-neighbour grids** — declare the native canvas and generate at 4× (128×128 → 512×512); strength 1.0. ⚠️ **Experimental** — a 1000-step checkpoint of a planned 5000-step run. Exact pixels and palette need a separate postprocessor. | 591 MB | [![][gh-ij]](https://huggingface.co/ij/PixelTune-MiniMax-H3-LoRA) |
| Pixel-Art (inline) | ![Style][ltype-style] | Pixel-art style with a darker palette and lo-fi game-screen look. Trigger `inline-pixel,`, strength 1.0; ⚠️ gated (accept licence); often adds a garbled dark top bar. | 467.1 MB | [![][gh-inlineresearch]](https://huggingface.co/inlineresearch/minimax-h3-pixel-art-lora/resolve/main/minimax-h3-pixel-art-lora.safetensors) |
| Combat Base V2 | ![Motion][ltype-motion] | Combat, action, and dialogue motion base. | 155 MB | [![][gh-JOKER141]](https://huggingface.co/JOKER141/MiniMax-H3-Combat-Base-V2) |
| Motion Continuity Repair | ![Motion][ltype-motion] | Repairs sub-second "dropped-chain" moments — sudden slow-mo, missing transitions, broken interactions. Optional trigger `bunny_crisp_motion`; ≈0.9 standalone, 0.5–0.7 with Combat, 0.2–0.3 on the stage-2 refine. | 155 MB | [![][gh-JOKER141]](https://huggingface.co/JOKER141/MiniMax-H3-General-Motion-Continuity-Repair) |
| Weapon Combat | ![Motion][ltype-motion] | Weapon-trajectory continuity, attack/defense interaction, spatial combat (mounted, group). Trigger `BUNNY 🐇`. | 148 MB | [![][gh-JOKER141]](https://huggingface.co/JOKER141/MiniMax-H3-Weapon-Combat-LoRA) |
| GunFu | ![Motion][ltype-motion] | Cinematic gunfights and close-quarters gun-fu — ranged firefights through contact, throws and struggle in one sequence. Trigger `BUNNY 🐇`, start at 0.9; pairs with `Combat Base V2` (0.5) + `Motion Continuity Repair` (0.3). BASE not included. | 148 MB | [![][gh-JOKER141]](https://huggingface.co/JOKER141/MiniMaxH3-GunFu-Gunfight-LORA) |
| Anime Fight | ![Motion][ltype-motion] | Anime fight choreography pilot — expressive fighting motion; trigger `h3fyt`, strength 0.6 (0.4–0.8). ⚠️ Pilot quality — limb and weapon artifacts in fast cuts. | 591.5 MB | [![][gh-nexurlabs]](https://huggingface.co/nexurlabs/minimax-h3-anime-fight-lora/resolve/main/minimax_h3_anime_fight_pilot.safetensors) |
| Wushu Action | ![Motion][ltype-motion] | Human martial-arts motion (punches, kicks, spins, staff); no fixed trigger — describe the action. Load `_pruned` at 0.8–1.0; Turbo-compatible. | 155 MB · 310 MB | [![][gh-Jojocodex]](https://huggingface.co/Jojocodex/minimax-h3-wushu-action-lora) |
| Wushu Action v7 | ![Motion][ltype-motion] | Current **E3** build; trigger `wushu_action`; pairs with Combat Base V2 / Motion Continuity Repair; ~25 steps on the int8 base. | 569 MB | [![][gh-Jojocodex]](https://huggingface.co/Jojocodex/wushu-action-v7-minimax-h3-fl2va-ref2va-lora) |
| Wushu Action v8 | ![Motion][ltype-motion] | Movement / force-transfer trainer from untextured three-view mannequin animation — white-mannequin/black-void output is by design. Trigger `wushu_action` must lead the prompt; 0.6–0.8 for real scenes, 0.9–1.0 for reference sheets. Limits: 1.3–3 s clips, single person. | 569 MB | [![][gh-Jojocodex]](https://huggingface.co/Jojocodex/wushu-action-v7-minimax-h3-fl2va-ref2va-lora) |
| Better Human Motion | ![Motion][ltype-motion] | Natural, consistent human movement (gait, gesture, weight shift); strength 0.4–0.8. | 296 MB | [![][gh-vpakarinen]](https://huggingface.co/vpakarinen/better-human-motion-h3-lora) ┊ [![][badge-civitai]](https://civitai.red/models/2734359) |
| Silent Acting | ![Motion][ltype-motion] | Silent-acting performance — mime, gestures and direct-to-camera reactions without dialogue. ⚠️ Gated (manual approval); MiniMax H3 Community License. | 568.8 MB | [![][gh-SOLRICKS]](https://huggingface.co/SOLRICKS/Silent-Acting-MiniMax-H3) |
| Natural Facial Motion | ![Motion][ltype-motion] | Natural facial expressions and micro-expressions for T2V / I2V. ⚠️ Gated (manual approval); MiniMax H3 Community License. | 568.8 MB | [![][gh-SOLRICKS]](https://huggingface.co/SOLRICKS/Natural-Facial-Motion-MiniMax-H3) |
| Face Motion · 384p | ![Motion][ltype-motion] | Copies facial expressions, speech, gaze and head motion from a video via a per-person pastel head mesh; trigger `face_motion:`. ⚠️ Experimental; real faces only. | 41.8 MB · 295.8 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_face_motion_v1.0_ref2va_fro98_384p.safetensors) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_face_motion_v1.0_ref2va_384p_full.safetensors) |
| Face Motion · 512p | ![Motion][ltype-motion] | Same face-motion transfer with a single studio-blue head mesh; trigger `face_motion:`. ⚠️ Experimental; real faces only. | 27.1 MB · 295.8 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_face_motion_v1.0_ref2va_fro98_512p.safetensors) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_face_motion_v1.0_ref2va_512p_full.safetensors) |
| Motion Enhancer (4/8-step) | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | NSFW motion enhancer stacked on LightX2V's distilled FL2V turbo LoRA; **two files** — 4-step (1.31 GB) and 8-step (1.86 GB, the original). ⚠️ No trigger word or recommended strength documented. | 1.31 GB · 1.86 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/minimax-h3_fl2v_8Step_motion_enhancer) |
| Motion Adapter | ![Motion][ltype-motion] | Fast-motion repair for the de-rope pass of [ComfyUI-MAINodes](https://github.com/matlowai/ComfyUI-MAINodes) — not a general-purpose motion LoRA. Apply to the de-rope pass only, stock `LoraLoaderModelOnly`, strength 1.0 / 0.75. | 63 MB each | [![][gh-MATLOWAI]](https://huggingface.co/MATLOWAI/MiniMax-H3-Motion-Adapter) |
| Icy Twerk Pro MAX | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | Volleyball-scene twerking motion LoRA; trigger `icytwerk`. | 148 MB | [![][gh-0001hmnt]](https://huggingface.co/0001hmnt/MinimaxH3_LoRa_Icy_Twerk_Pro_MAX/resolve/main/MinimaxH3_IcyTwerkPROmaxV2.safetensors) |
| Spatial Physics | ![Physics][ltype-physics] | Object physics — collision, stacking, falling, occlusion; complements the wushu LoRA, stacks with Turbo. | 155 MB · 310 MB | [![][gh-Jojocodex]](https://huggingface.co/Jojocodex/minimax-h3-spatial-physics-lora) |
| Yunjing | ![Camera][ltype-camera] | Cinematic camera movement (push in/out, orbit, tracking, handheld); trigger `yunjing`; stacks with Turbo. | 310 MB · 620 MB | [![][gh-Jojocodex]](https://huggingface.co/Jojocodex/minimax-h3-yunjing-lora) |
| Camera Motion | ![Camera][ltype-camera] | Dedicated camera-motion LoRA, separate from `Yunjing` — use one or the other per shot; ships a motion-prompt library. | 155 MB | [![][gh-Jojocodex]](https://huggingface.co/Jojocodex/minimax-h3-Camera-Motion-lora) |
| Third Person View | ![Camera][ltype-camera] | Game-CG / HUD look — over-the-shoulder tracking, third-person follow shots, first-person POV transitions and game UI overlays. No trigger phrase documented. | 592 MB | [![][gh-WarmBloodAban]](https://huggingface.co/WarmBloodAban/Minimax_H3_LoRAs) |
| CrossView Warp v1 | ![Camera][ltype-camera] | Novel-view synthesis for **Ref2VA** — re-renders a clip from a camera offset (azimuth/elevation). Needs a depth-warp input from the [CrossViewWarp](https://github.com/cseti007/ComfyUI-CrossViewWarp) node (+ MoGe) wired as an Add Guide at frame 0; trigger `crossview`, strength 0.8. | 569 MB | [![][gh-Cseti]](https://huggingface.co/Cseti/MiniMax-H3_Ref2VA-LoRA-CrossView-Warp_v1) |
| Handheld Shaky Cam | ![Camera][ltype-camera] | Handheld / shaky-cam camera movement; Civitai mirror, no trigger word. Use one camera LoRA per shot. | 74 MB | [![][gh-neph1]](https://huggingface.co/neph1/minimax_h3_handheld_shaky_camera) |
| Mello's GoPro Fisheye | ![Camera][ltype-camera] | GoPro-style fisheye footage — wide close-to-lens angles, handheld selfie/POV shake and noisy VHS texture. Trigger `F1ish5y5`, weight 0.85. | 295.8 MB | [![][gh-MelloModels]](https://huggingface.co/MelloModels/Mellos_Gopro_Fisheye_Lens_Minimax_H3/resolve/main/Mello_GoPro_V1_Public_Release.safetensors) ┊ [![][badge-civitai]](https://civitai.red/models/3096923) |
| Mello's Phone | ![Camera][ltype-camera] ![NSFW][ltype-nsfw] | ⚠️ NSFW — amateur phone-camera look: handheld shake, harsh phone flash and low-light POV. Optional trigger `p3n1s`, weight 0.85. | 295.8 MB | [![][gh-MelloModels]](https://huggingface.co/MelloModels/Mellos_Phone_Minimax_H3/resolve/main/Mello_Phone_V2_Public_Release.safetensors) ┊ [![][badge-civitai]](https://civitai.red/models/3098055) |
| ORB360 CardSpin | ![Camera][ltype-camera] | Ref2VA orbit / card-spin: `ORB360_CW` orbits a frozen subject 360°; `ORB360_CARDSPIN` spins the photo like a thin card. Model-only LoRA node at 1.0; one reference image + a `prompts/` caption. | 569 MB | [![][gh-MATLOWAI]](https://huggingface.co/MATLOWAI/MiniMax-H3-ORB360-CardSpin) |
| ReFrame Video Inpainting | ![Utility][ltype-utility] | Ref2VA re-framing — fills grey (RGB 128) gaps left by moved or reframed subjects. ⚠️ Needs the ReFrameVideo editor and its ComfyUI-Reframe nodes; community licence excludes EU/UK/KR/US. | 568.8 MB | [![][gh-VoidEclipseAI]](https://huggingface.co/VoidEclipseAI/MiniMax-H3-ReFrame-VideoInpainting-LoRA/resolve/main/ReFrameVideo-H3-LoRA-v1.safetensors) |
| Variable Clock | ![Motion][ltype-motion] | Variable frame-rate timing LoRAs for slow motion and hold clips; seven Stage-2 clock variants. ⚠️ Needs the experimental MAINodes `exp-stage2-rys` branch. | 235–284 MB | [![][gh-MATLOWAI]](https://huggingface.co/MATLOWAI/MiniMax-H3-Variable-Clock) |
| AnimateDiff V2 | ![Motion][ltype-motion] | AnimateDiff-style surreal motion with H3's photographic look; 17-checkpoint source archive. Trigger `AnimateDiff, `; ⚠️ flagship adapter in the companion release repo. | 90.3 MB | [![][gh-kentskooking]](https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-V2-Source) ┊ [![][gh-kentskooking]](https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs/resolve/main/H3_AnimateDiff_V2_768.safetensors) |
| Anim2D Motion V1 | ![Motion][ltype-motion] | Classic 2D animation motion — smears, squash-and-stretch and snappy arcs. Trigger `Anim2D, `; ⚠️ quantized bases need `H3ExperimentsBypassLoRA`; bundled workflows. | 90.3 MB | [![][gh-kentskooking]](https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs/resolve/main/H3_Anim2D_Motion_V1_768.safetensors) |
| StopMot Motion V1 | ![Motion][ltype-motion] | Stop-motion and claymation cadence — stepped timing and handcrafted motion. Trigger `StopMot, `; ⚠️ quantized bases need `H3ExperimentsBypassLoRA`. | 90.3 MB | [![][gh-kentskooking]](https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs/resolve/main/H3_StopMot_Motion_V1_768.safetensors) |
| AnimateDiff V2 Ref2VA | ![Motion][ltype-motion] | Ref2VA version of AnimateDiff V2's surreal morphing motion. Trigger `admv2`; ⚠️ needs an H3 Ref2VA base. | 90.3 MB | [![][gh-kentskooking]](https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs/resolve/main/H3_AnimateDiff_V2_Ref2VA_768.safetensors) |
| Turnaround | ![Utility][ltype-utility] | One reference + one instruction → five progressively rotated views of the subject in a single pass. | 60 MB | [![][gh-matlod]](https://huggingface.co/matlod/minimax-h3-turnaround) |
| Five View | ![Utility][ltype-utility] | Multi-angle character sheet — five views of a subject in one pass; RunningHub-hosted, runs locally. | 60 MB | [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-five-view-512-s1500.safetensors-lora) |
| Digicam Realism Improve | ![Style][ltype-style] | Camera-simulation realism — sensor noise and a photographic look; RunningHub-hosted, no trigger word documented. | 148 MB | [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-digicam-realism-improve-lora) |
| Intimate Vocalization | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | NSFW — generates intimate vocalization with matching body motion, for both the audio and picture. Trigger `moawxx`; strength **0.6–0.85** — 1.0 degrades quality. | 148 MB | [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-moawxx-female-pleasure-moans-body-writhing-minimax-h3-lora) |
| Intimate POV | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — adult POV intimacy motion; trigger `tit_fuck`. | 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax-H3-Tit_Fuck) |
| Motion Transfer | ![Motion][ltype-motion] | Reference character performs the guide motion; trigger `motion_transfer:`. | 176 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_motion_transfer_v1.0_ref2va.safetensors) |
| Motion Transfer TARA | ![Motion][ltype-motion] | Motion transfer with a frame-aligned native video reference; trigger `motion_transfer:`. | 121 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_motion_transfer_tara_v1.0_ref2va.safetensors) |
| Motion Transfer FFP | ![Motion][ltype-motion] | First-frame edit propagates through the clip; trigger `vfx_edit:`. | 219 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_motion_transfer_ffp_v1.0_ref2va.safetensors) |
| Motion Transfer v2.0 | ![Motion][ltype-motion] | Pictures perform the guide's motion; trained without guide latents, so use it with TARA. Trigger `motion_transfer:`. | 376.4 MB · 1.15 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_motion_transfer_v2.0_ref2va_fro99.safetensors) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_motion_transfer_v2.0_ref2va.safetensors) |
| Live Wallpaper R32 | ![Motion][ltype-motion] | Animates one to three reference images; trigger `live_wallpaper:`. | 296 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_live_wallpaper_v1.0_ref2va_r32.safetensors) |
| Live Wallpaper R64 | ![Motion][ltype-motion] | Camera-aware live-wallpaper build; trigger `live_wallpaper:`. | 592 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_live_wallpaper_v1.0_ref2va_r64.safetensors) |
| Intimate Detail (preview) | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | Refines close-up intimate anatomy detail; trigger `pussy4nus`, strength 0.8–0.87. ⚠️ The rear detail still needs more training. | 597 MB | [![][gh-0001hmnt]](https://huggingface.co/0001hmnt/MinimaxH3_FineLoRas_Pussy_and_Anus_preview/resolve/main/MinimaxH3_Pussy4nus_Epoch80.safetensors) |
| Equi360 | ![Utility][ltype-utility] | Full-sphere monoscopic equirectangular 360° video with native audio; trigger `equirect360`. | 125 MB | [![][gh-shamanic]](https://huggingface.co/shamanic/minimax-h3-equi360-lora) |
| 360° Equirect | ![Utility][ltype-utility] | Monoscopic equirectangular 360° video with native audio, sibling to `Equi360`. Trigger `eqr360` + a layout sentence; strength **0.75**. ⚠️ Pass the **direct file URL** to fal, not the repo id. | 125 MB | [![][gh-rehan--fal]](https://huggingface.co/rehan-fal/minimax-h3-360-equirect-lora) |
| VR180 SBS | ![Utility][ltype-utility] | Stereoscopic **VR180** — left- and right-eye 180° hemispheres in one 21:9 frame with native audio. Trigger `vr180sbs` + layout sentence; strength **1.0** (lower fades to mono); 768P native. | 125 MB | [![][gh-rehan--fal]](https://huggingface.co/rehan-fal/minimax-h3-vr180-sbs-lora) |
| Lineart Anime | ![Utility][ltype-utility] | Anime line-art video → fully colored anime output (Ref2VA video-reference workflow). | 1.26 GB | [![][gh-DiffSynth-Studio]](https://huggingface.co/DiffSynth-Studio/MiniMax-H3-LoRA-LineartAnime) |
| LMS | ![Utility][ltype-utility] | "A little more sharpness" — V2V sharpener: the source clip is fed as an **aligned latent guide** (native `MiniMaxH3AddGuide`, frame 0, same resolution) instead of a reference block. Trigger caption in the card; ships a ComfyUI workflow. | 1.15 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_lms_v1.0_r64.safetensors) |
| LMS Repair | ![Utility][ltype-utility] | Second pass that repairs comb-like motion streaks and adds sharpness; fixed caption, can shift some colors. | 101.0 MB · 58.5 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_lms_v1.0_repair_fro99.safetensors) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_lms_v1.0_repair_alternative_fro99.safetensors) |
| Character Swap Preprocessor Map | ![Utility][ltype-utility] | Swaps up to 3 color-marked subjects from normal maps or DWPose; trigger `character_swap:`. | 203.3 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_character_swap_v1.0_preprocessor_map_fro099.safetensors) |
| Subtitle Control | ![Utility][ltype-utility] | Stops burned-in subtitles and restores control over on-screen text — quote-free `<d>[Lang] line</d>` dialogue stays off-screen. Scale 1.0. ⚠️ Built for the H3 hybrid (FL 1–25 + REF 26–50) base, e.g. Singularity — not stock FL2VA. Apache-2.0. | 62.6 MB | [![][gh-Justlora]](https://huggingface.co/Justlora/MinimaxH3-Subtitle-Control-LoRA/resolve/main/contextir-hybird-v0.1.safetensors) |
| H3-World | ![Utility][ltype-utility] | Interactive world model — keyboard controls → language instructions → directed-attention routing; needs a directed-attention patch. | 131 MB | [![][gh-DANNY621]](https://huggingface.co/DANNY621/H3-World) |
| FaceSwap REF2VA | ![Utility][ltype-utility] | Identity face-swap for Ref2VA — replaces the driving video's face with a reference image's identity. Trigger `Faceswap`, strength 1.0; ships a [CRT-Nodes](https://huggingface.co/UntMods/FaceSwap_MiniMaxH3_REF2VA/tree/main) workflow (input must follow the H3 format). Apache-2.0. | 63 MB | [![][gh-UntMods]](https://huggingface.co/UntMods/FaceSwap_MiniMaxH3_REF2VA) |
| Character Swap v1.5 | ![Utility][ltype-utility] | Whole-character replacement for Ref2VA — source clip `<Video 1>`, replacement `<Picture 1>`; the prompt names who to swap. No trigger word; strength 1.0; v1.5 is the recommended checkpoint. ⚠️ Edit targets are single stills; multi-character replacement, motion timing and expressions stay unreliable. | 148 MB | [![][gh-akatz--ai]](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA/resolve/main/h3_character_swap_v1.5.safetensors) |
| Person Remover v1 | ![Utility][ltype-utility] | Ref2VA video editing — removes a tracked person and reconstructs the background. Instruction-style captions, no trigger word; strength 1.0. Needs [H3 Relay](https://github.com/akatz-ai/h3-relay) and **SAM 3.1** for the mask; experimental. | 148 MB | [![][gh-akatz--ai]](https://huggingface.co/akatz-ai/MiniMax-H3-Person-Remover-LoRA) |
| People & Vehicle Removal | ![Utility][ltype-utility] | Ref2VA editing that removes people and vehicles from perspective and 360° panoramic video. ⚠️ Licence prompt + territory limits. | 125.2 MB | [![][gh-jialidddh]](https://huggingface.co/jialidddh/MiniMax-H3-People-Vehicle-Removal-LoRA/resolve/main/MiniMax-H3-People-Vehicle-Removal-Ref2VA-v1-step1000.safetensors) |
| Background Replace v3 | ![Utility][ltype-utility] | Background replacement via a rank-concatenation merge of five other authors' LoRAs. ⚠️ Untested in video generation; mixes FL2VA and Ref2VA sources; grants no new licence. | 1.78 GB | [![][gh-NyckM]](https://huggingface.co/NyckM/Background_Replace_Minimax_H3) |
| VBVR I2V | ![Utility][ltype-utility] | I2V LoRA improving object consistency and action logic; fewer duplication, clipping and interpenetration. No trigger word documented. Apache-2.0. | 142 MB | [![][gh-LiconStudio]](https://huggingface.co/LiconStudio/Minimax-H3-VBVR/resolve/main/H3-Licon-VBVR-I2V.safetensors) ┊ [V2](https://huggingface.co/LiconStudio/Minimax-H3-VBVR/resolve/main/H3-Licon-VBVR-I2V-V2.safetensors) ┊ [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3/resolve/main/licon-vbvr/H3-Licon-VBVR-I2V.safetensors) |
| Uncut Body Enhancement | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | NSFW — intimate / coach-bate style body enhancement for T2V or I2V stabilization; trigger `1_CBUNCT`. RunningHub-hosted. | 148 MB | [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-mans-p-uncut-lora) |
| Facial Realism Closeup | ![Style][ltype-style] | Realistic close-up faces; rank-16 LoRA trained on blocks 25–49 only. Trigger `Facial Realism`. RunningHub-hosted. | 71 MB | [![][gh-RunningHubAI]](https://huggingface.co/RunningHubAI/rh-minimax-h3-facial-realism-closeup-lora) |
| Style Transfer | ![Style][ltype-style] | Transfers a visual style from an image or prompt; trigger `style_transfer:`. | 592 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_style_transfer_v1.0_r64.safetensors) |
| Monet Style | ![Style][ltype-style] | Monet-inspired impressionist look for FL2VA; trigger `monetstyle`. | 62.6 MB | [![][gh-neonforestmist]](https://huggingface.co/neonforestmist/Minimax_H3_Monet_Style_LoRA/resolve/main/minimax-h3-monet-style-lora.safetensors) |
| Age Slider v4 | ![Utility][ltype-utility] | Age-progression control — dial a subject older or younger while keeping identity and scene. Two builds: **v4** T2V and a **Ref2VA** version labelled untested/experimental; ⚠️ no documented strength or workflow. | 74 MB · 148 MB | [![][gh-Playtime--AI]](https://huggingface.co/Playtime-AI/Minimax_H3-Age_Slider) |
| VFX Edit | ![Utility][ltype-utility] | Prompt-directed VFX editing with an aligned source clip; trigger `vfx_edit:`. | 1.16 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_vfx_edit_v1.0_r128.safetensors) |
| VFX Edit FFP | ![Utility][ltype-utility] | Higher-resolution VFX editing with first-frame propagation; trigger `vfx_edit:`. | 1.16 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_vfx_edit_v1.0_r128_ffp.safetensors) |
| Head Swap | ![Utility][ltype-utility] | Reference-image head replacement over an aligned clip; trigger `head_swap:`. | 296 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_head_swap_v1.0_r32.safetensors) |
| Character Swap v1.1 | ![Utility][ltype-utility] | Replaces the guide subject with a reference character; trigger `body_swap:`. | 77 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_character_swap_v1.1_ref2va_fro.safetensors) |
| Character Swap v1.0 | ![Utility][ltype-utility] | Earlier character-swap build; trigger `body_swap:`. | 592 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_character_swap_v1.0_ref2va_r64_gl.safetensors) |
| SolarRenderer control | ![Utility][ltype-utility] | Control LoRA for SolarRenderer's structure-conditioned video-to-video; six-part prompt. Pairs with the SolarRenderer 4-step rows in [Turbo](#checkpoints). | 721.7 MB · 5.47 GB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/solarrenderer/solarrenderer_control_comfy_fro_dyn99.safetensors) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/solarrenderer/solarrenderer_control_comfy.safetensors) |
| Beauty & Clarity Enhancer | ![Utility][ltype-utility] | Sharper details, cleaner faces and backgrounds; two epochs. ⚠️ HF mirror of Civitai model 3025511. | 296 MB each | [![][gh-Zakyrie]](https://huggingface.co/Zakyrie/minimax-h3-beauty-clarity-enhancer/resolve/main/MiniMaxH3_Enhancer_minimaxh3_3432130_epoch_5.safetensors) ┊ [![][gh-Zakyrie]](https://huggingface.co/Zakyrie/minimax-h3-beauty-clarity-enhancer/resolve/main/MiniMaxH3_Enhancer_minimaxh3_3432130_epoch_10.safetensors) |
| Upscale Refiner INT8 | ![Utility][ltype-utility] | Detail-refining LoRA for the H3 latent upscaler. ⚠️ Needs the SOLRICKS upscaler node. | 1.75 GB | [![][gh-SOLRICKS]](https://huggingface.co/SOLRICKS/MiniMax-H3-Upscaler/resolve/main/h3_upscale_refiner_int8.safetensors) |
| AnyFlow WIP | ![Research][ltype-research] | SimpleTuner WIP checkpoints; not production-tuned. Repo now gated. | — | [![][gh-bghira]](https://huggingface.co/bghira/minimax-h3-anyflow-wip) |
| Pruned Ref2VA Delta | ![Research][ltype-research] | Randomized-SVD captures of the pruned FL2VA↔Ref2VA weight difference, both directions; mechanically extracted, not generation-tested. | 2.41–9.36 GB | [![][gh-ethanfel]](https://huggingface.co/ethanfel/MiniMax-H3-Pruned-Ref2VA-Delta-LoRAs-Experimental) |
| FL2VA↔Ref2VA Delta | ![Research][ltype-research] | BF16 capture of the FL2VA↔Ref2VA difference (same class as ethanfel's); no confirmed use case yet. | 2.40 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/MiniMax-H3-experimental/tree/main/loras) |
| NTT | ![Research][ltype-research] | "NTT" v2; no model card — purpose and triggers undocumented, use at own discretion. | 1.12–4.48 GB | [![][gh-adehong]](https://huggingface.co/adehong/minimax-h3-ntt-lora) |
| CWM System-Chat | ![Research][ltype-research] | Five research adapters from 1344×768 q4 System-Chat runs on Ref2VA; inference + LoRA warm-start only. | 2.39 GB each | [![][gh-NTU-yiwen]](https://huggingface.co/NTU-yiwen/awm-minimax-h3-new1344-lora-checkpoints) |
| ai-toolkit Training Adapters | ![Research][ltype-research] | Seven undocumented **distillation** adapters from ostris's [ai-toolkit](https://github.com/ostris/ai-toolkit) H3 training work; trainer/validation artifacts rather than finished releases. | 148–334 MB | [![][gh-ostris]](https://huggingface.co/ostris/minimax_h3_training_adapter) |
| RAVEN Streaming | ![Research][ltype-research] | Real-time autoregressive video extrapolation — turns H3 into a causal streaming generator. Academic preview, undertrained texture. | ≈5.1 GB | [![][gh-mvp--lab]](https://huggingface.co/mvp-lab/MiniMax-H3-RAVEN-Streaming-LoRA) |

#### CivitAI listings

LoRAs published on CivitAI. Some releases cover several base models — choose the **MiniMax H3** version on the page. ⚠️ Pages use a browser check and downloads may need a CivitAI account.

| Name | Type | Description | Size | Download |
| :--- | :---: | :--- | :---: | :---: |
| Clementine (character) | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — consistent fictional character; triggers `zclclementine`, `zclclementinewoman`. Ships Character, RefLoRA and RefMod builds. | 142–145 MB | [![][badge-civitai]](https://civitai.red/models/3033293) ┊ [![][badge-civitai]](https://civitai.red/models/3033305) |
| SERENA Belrose | ![Character][ltype-character] | Fictional lakeside criminologist character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2884117) |
| Nevaeh Belwyn | ![Character][ltype-character] | Fictional antiquarian character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3026917) |
| Minnie Belwyn | ![Character][ltype-character] | Fictional miniature-portrait painter character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3037068) |
| Claudia WhiteMoon | ![Character][ltype-character] | Fictional steampunk athlete character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2762873) |
| Leyla Phoenix | ![Character][ltype-character] | Fictional otherworldly model character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2699858) |
| Sam Bramblepot | ![Character][ltype-character] | Fictional gnome gardener; trigger `samlora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2725096) |
| Nox | ![Character][ltype-character] | Fictional living-shadow character; trigger `noxlora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2727604) |
| Veyra — Crimson Character | ![Character][ltype-character] ![NSFW][ltype-nsfw] | Gothic vampire character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3016812) |
| Looney Red Riding Hood | ![Character][ltype-character] | Dark-fantasy Red Riding Hood character; trigger `LRRH`. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3038353) |
| LORU & RIBS — Salt Flat Symphony | ![Character][ltype-character] | Skeleton duo in layered streetwear on reflective flats. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3030383) |
| LORU & RIBS — Christmas Bone Dance | ![Character][ltype-character] | Skeleton duo in winter knitwear scenes. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3038289) |
| Japanese / Brazilian Looks | ![Character][ltype-character] | Japanese and Brazilian appearance cues; triggers `japanese`, `brazilian`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3037922) |
| Muscular Girl (alpha) | ![Character][ltype-character] | Muscular female character; trigger `muscular girl`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3038063) |
| Western Figure Study | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — Western female figure study; trigger `Western Woman Boobs`. | 138 MB | [![][badge-civitai]](https://civitai.red/models/3037792) |
| Lucie Belwyn | ![Character][ltype-character] | Fictional Belwyn family character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3036183) |
| Darcy Belwyn | ![Character][ltype-character] | Fictional Bruges heiress character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3019448) |
| Antonia Nordhaven | ![Character][ltype-character] | Fictional Swedish coastal-family character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3018175) |
| Kimberly Wilson | ![Character][ltype-character] | Fictional teacher character; trigger `kimwilson`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2961210) |
| Elizabeth WhiteMoon | ![Character][ltype-character] | Fictional steampunk archivist character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3033884) |
| Lara WhiteMoon | ![Character][ltype-character] | Fictional steampunk character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3019705) |
| Lina | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — consistent character in natural motion; trigger `lina_vid2`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3036339) |
| Fictional Volleyball Player | ![Character][ltype-character] | Fictional Japanese volleyball player; triggers `ai39`, `Japanese woman`. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3033252) |
| Tia | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — fictional dark-haired character; trigger `young woman Tia`. | 233 MB | [![][badge-civitai]](https://civitai.red/models/2989200) |
| Game Heroines | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — Princess Peach, Rosalina and Samus looks. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3007369) |
| Michaela Gobielle | ![Character][ltype-character] | Fictional character; trigger `mikalora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3032168) |
| Shruti | ![Character][ltype-character] ![NSFW][ltype-nsfw] | Fictional character; trigger `shruti2x`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3031209) |
| Maya Belwyn | ![Character][ltype-character] | Fictional Belwyn family character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3028320) |
| Barbara | ![Character][ltype-character] | Fictional mature character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2560429) |
| Sister Vita Nox | ![Character][ltype-character] | Fictional warrior-nun character; trigger `w4rriorn8n`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3030939) |
| Noodles the Jellyfish | ![Character][ltype-character] | Jellyfish character with bouncy motion; trigger `t3nc`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3029800) |
| Ashleigh M Phoenix | ![Character][ltype-character] | Fictional photography-curator character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2998843) |
| Guin | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — fictional blonde character; trigger `Guin`. | 233 MB | [![][badge-civitai]](https://civitai.red/models/1858057) |
| Renee Hopkins | ![Character][ltype-character] | Fictional character; trigger `reneehopkins`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3029626) |
| Kaida Pax | ![Character][ltype-character] | Fictional dragon-woman character; trigger `kaidapax`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2453861) |
| Fern (bvga) | ![Character][ltype-character] | Fern character in the author's art style; trigger `bvgaFern`. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3026210) |
| Diya Von Vergin | ![Character][ltype-character] | Fictional English aristocrat character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3015175) |
| Iman Belwyn | ![Character][ltype-character] | Fictional Belwyn family character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2934660) |
| Flat Lindsay | ![Character][ltype-character] | Fictional character; trigger `flatlindsaylora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2791401) |
| Bonnie Rabbit | ![Character][ltype-character] | Fictional rabbit-girl character; trigger `bonnielora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2451356) |
| Mira Thistlewhisk | ![Character][ltype-character] | Fictional mouse-girl character; trigger `miralora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2445876) |
| Savannah Phoenix | ![Character][ltype-character] | Fictional bikini-model character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3042167) |
| Aevra Picard | ![Character][ltype-character] | Fictional character; trigger `aevralora`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2720855) |
| Princess Belwyn | ![Character][ltype-character] | Fictional Belwyn family character. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3042028) |
| Ruth Belwyn | ![Character][ltype-character] | Fictional Belwyn family character. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3044125) |
| Esther NordhavenLove | ![Character][ltype-character] | Fictional Swedish coastal-family character. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3047536) |
| Dr. Octavia Incirrina | ![Character][ltype-character] | Fictional octopus-woman doctor; trigger `octavialora`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3044497) |
| Bertie Wells | ![Character][ltype-character] | Fictional subterranean-dweller character; trigger `bertielora`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3048314) |
| Lena Mossclaw | ![Character][ltype-character] | Fictional catgirl character; trigger `lenalora`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/2443132) |
| CivChan | ![Character][ltype-character] | Unofficial CivitAI mascot character. | 233.2 MB | [![][badge-civitai]](https://civitai.red/models/2768290) |
| Dhev V. Arleatz | ![Character][ltype-character] | Character LoRA; no description published. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3045319) |
| Nola — Southern Street Muse | ![Character][ltype-character] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — consistent Southern street-muse character; triggers `znolanola`, `znolawoman`. Core LoRA plus RefLoRA + RefMod builds; both listings ship the same weights. | 142.3 / 145.3 MB + 1.5 MB RefMod | [![][badge-civitai]](https://civitai.red/models/3041979) ┊ [![][badge-civitai]](https://civitai.red/models/3041940) |
| Staci 80s | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — fictional 1980s party-girl character. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3035617) |
| Roxana | ![Character][ltype-character] ![NSFW][ltype-nsfw] | ⚠️ NSFW — character LoRA; test upload with no description. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3049378) |
| Manga Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | Manga-style rendering from reference images. | 71 MB | [![][badge-civitai]](https://civitai.red/models/2032489) |
| Latex Outfit | ![Style][ltype-style] | Glossy latex outfit with pastel hair and neon-noir lighting. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2359957) |
| INBT Cel Style | ![Style][ltype-style] | Ink-outlined cel-animation look; trigger `inbtsint`. | 591 MB | [![][badge-civitai]](https://civitai.red/models/3038668) |
| Chibi Fish-Eye Motion | ![Style][ltype-style] | 2D anime fish-eye views with fast forward camera lunges. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3039219) |
| Anime Action Illustration | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — dark anime action illustration; trigger `Tasagi`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3034699) |
| Eminence in Shadow Style | ![Style][ltype-style] | Anime action-series look. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3036507) |
| Pastel Reverie | ![Style][ltype-style] ![NSFW][ltype-nsfw] | Surreal pastel dreamscape style. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3035963) |
| Teal & Orange Cinematic | ![Style][ltype-style] ![NSFW][ltype-nsfw] | Teal-and-orange cinematic colour grade. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3034814) |
| IllustratorCore CG | ![Style][ltype-style] | Realistic CGI rendering. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3034310) |
| Corrugated Cardboard | ![Style][ltype-style] | Corrugated-paper craft look; trigger `CorrugatedCardboard_TeraWatt`. | 233 MB | [![][badge-civitai]](https://civitai.red/models/3034286) |
| Euphoria Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — adult anime look. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3033357) |
| Adult Cartoon Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — exaggerated adult cartoon look; trigger `In the style of MNF`. | 142 MB | [![][badge-civitai]](https://civitai.red/models/3033139) |
| Glamour Illustration | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — exaggerated glamour illustration style. | 142 MB | [![][badge-civitai]](https://civitai.red/models/951576) |
| Sheer Nightwear | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — sheer nightwear outfit; trigger `sheer nighty`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3035162) |
| Thai Traditional Dress | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — Thai traditional dress; trigger `Thailand Tradition Dress`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3034204) |
| Cutout Shirt | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — shirt with chest cutouts. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3032590) |
| Imaishi Anime Style | ![Style][ltype-style] | Hiroyuki Imaishi / Trigger anime look. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3032525) |
| Black and White Film | ![Style][ltype-style] ![NSFW][ltype-nsfw] | Black-and-white film look. | 71 MB | [![][badge-civitai]](https://civitai.red/models/3032429) |
| Watercolor | ![Style][ltype-style] | Watercolor painting look; trigger `Watercolor_TW`. | 233 MB | [![][badge-civitai]](https://civitai.red/models/3015456) |
| Hataraki Ari Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — bold muscular anime look; trigger `hataraki ari`. | 142 MB | [![][badge-civitai]](https://civitai.red/models/1040711) |
| Disgaea Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — Disgaea anime look. | 71 MB | [![][badge-civitai]](https://civitai.red/models/2349096) |
| Cyberpunk 50s | ![Style][ltype-style] | Atomic-age retro-futurist look. | 569 MB | [![][badge-civitai]](https://civitai.red/models/2459421) |
| Teardrop Bikini | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — teardrop bikini outfit; trigger `Sterling Teardrop Bikini`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3029810) |
| Obsidian Nightmare | ![Style][ltype-style] | Dark surreal horror look. | 569 MB | [![][badge-civitai]](https://civitai.red/models/2749232) |
| Retro 90s Sci-Fi Anime | ![Style][ltype-style] ![NSFW][ltype-nsfw] | 1990s sci-fi anime look. | 71 MB | [![][badge-civitai]](https://civitai.red/models/2181774) |
| Leopard Lace Lingerie | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — leopard lace lingerie set. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3028231) |
| InstaPic | ![Style][ltype-style] | Candid social-media photo look; trigger `instapic`. | 147.9–295.8 MB | [![][badge-civitai]](https://civitai.red/models/2168120) |
| 3DCG Adult Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — polished 3DCG look; trigger `zy_3dcg`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3023233) |
| Modeling Clay | ![Style][ltype-style] | Modelling-clay / stop-motion look; trigger `ModelingClay_TeraWatt`. | 233 MB | [![][badge-civitai]](https://civitai.red/models/3025654) |
| Oil Painting | ![Style][ltype-style] | Oil-paint brushwork and texture; trigger `OilPainting_TeraWatt`. | 233 MB | [![][badge-civitai]](https://civitai.red/models/3021231) |
| 80s Fantasy Movie | ![Style][ltype-style] | Early-80s fantasy-film look; trigger `ArsMovieStill`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/789313) |
| Modern Beauty | ![Style][ltype-style] | Modern makeup and beauty look; trigger `MdrnBty`. | 142 MB | [![][badge-civitai]](https://civitai.red/models/3039837) |
| Water Foam World | ![Style][ltype-style] | Soft water-foam and bubble aesthetic. | 296 MB | [![][badge-civitai]](https://civitai.red/models/352317) |
| Retro Anime Mix | ![Style][ltype-style] | Late-1990s theatrical anime look. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2664480) |
| Earth from ISS | ![Style][ltype-style] | Low-Earth-orbit planetary views. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3044877) |
| CROWN InstaGirl | ![Style][ltype-style] | Raw phone-camera social-video look; trigger `crown_instagirl_real`. | 910 MB | [![][badge-civitai]](https://civitai.red/models/3044608) |
| Neon Pink Edge Glow | ![Style][ltype-style] | Neon-pink edge-glow style; trigger `n30nC1tron`. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3005852) |
| Frieren Anime Style | ![Style][ltype-style] | Frieren anime look, cast and voices; triggers `2d anime style`, `Frieren style`. | 285.1 MB | [![][gh-tazmannner]](https://huggingface.co/tazmannner/Frieren-H3-LoRA) ┊ [![][badge-civitai]](https://civitai.red/models/3045273) |
| Friend's POV | ![Style][ltype-style] | Handheld phone-video look; trigger `celsint`. | 591.1 MB | [![][badge-civitai]](https://civitai.red/models/3040960) |
| Smart Glasses POV | ![Style][ltype-style] | First-person smart-glasses look; trigger `povsint`. | 591.1 MB | [![][badge-civitai]](https://civitai.red/models/3040975) |
| Hataraki Ari Style (H3 v1) | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — anime style; no description published. | 568.8 MB | [![][badge-civitai]](https://civitai.red/models/3048118) |
| Wonder Shops | ![Style][ltype-style] | Fantasy shopfront settings; trigger `z1os`. ⚠️ Untested beyond training previews. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3049138) |
| Oral Intimacy | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — oral intimacy refinement; trigger `cunn1l1ngu5`. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3013815) |
| All-Fours Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — all-fours pose. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3038939) |
| Forward-Leaning Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — forward lean with hands on knees; trigger `Lean forward and place hands on the knees`. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3037346) |
| Intimate Teasing | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — POV intimate teasing with eye contact. | 250 MB | [![][badge-civitai]](https://civitai.red/models/3039167) |
| Intimate Close-Up Finish | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — close-up intimate finish for I2V and T2V. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3037936) |
| Intimate Accessory Detail | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — consistent intimate detail through motion. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3038278) |
| Intimate Duo | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — combined intimate motion. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3023529) |
| Oral Intimacy v1.5 | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — oral intimacy motion, updated build. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3033120) |
| Intimate Embrace | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — close-contact intimacy for T2V / I2V / Ref2V. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3034804) |
| Intimate Reclined Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — reclined intimate pose. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3033260) |
| Restrained Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — restrained all-fours pose. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3034403) |
| Lap Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — seated lap pose. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3007220) |
| Intimate Motion AIO | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — all-in-one intimate motion; trigger `hmmotion`. | 592 MB | [![][badge-civitai]](https://civitai.red/models/2834417) |
| Casting Poses | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — casting-scene positions. | 80 MB | [![][badge-civitai]](https://civitai.red/models/3032514) |
| Intimate Finish | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — intimate finish effect. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3022363) |
| Spooning Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — spooning intimacy. | 296 MB | [![][badge-civitai]](https://civitai.red/models/1803312) |
| Intimate Rear | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — rear-entry intimacy. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3031553) |
| Intimate Portrait | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — post-intimacy close-up. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3031433) |
| Intimate Self-Pose | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — self-restraint pose; trigger `n1ppl3suck1ng`. | 284 MB | [![][badge-civitai]](https://civitai.red/models/2984096) |
| Intimate I2V Motion | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — close-contact I2V motion. | 1.16 GB | [![][badge-civitai]](https://civitai.red/models/2364658) |
| Body Growth | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — subject grows larger; trigger `grows bigger`. | 38 MB | [![][badge-civitai]](https://civitai.red/models/1951971) |
| Facial Expressions | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — facial close-up motion. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3029113) |
| Intimate Close Effect | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — intimate finish motion; trigger `hmcumshot3`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2857340) |
| Intimate Ref2VA | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — intimate Ref2VA motion. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3028491) |
| Gay Intimacy | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — gay intimacy scenes. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3027138) |
| Face Impact | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — face-impact motion. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3026497) |
| Intimate POV Detail | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — first-person intimate detail. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3043798) |
| Intimate Spread Motion | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — single intimate motion; trigger `spread_labia`. | 1.16 GB | [![][badge-civitai]](https://civitai.red/models/2885332) |
| Lactation Detail | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — lactation detail; trigger `lactating`. | 74 MB | [![][badge-civitai]](https://civitai.red/models/3043582) |
| Extreme Intimate Close-Up | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — extreme close-up POV. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2997521) |
| Fight Flow | ![Motion][ltype-motion] | Continuous fight choreography and weapon motion. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/2989579) |
| Size-Difference Fantasy | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — giant-held-figure concept; H3 build. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/1319951) |
| Intense Intimacy | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — intense intimacy concepts; 2D and 3D H3 builds. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/1332917) |
| Oral Intimacy (K3NK) | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — oral intimacy motion; trigger `1rrum4t10`. | 284.4 MB | [![][badge-civitai]](https://civitai.red/models/3025384) |
| Intimate Grind | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — intimate grinding motion. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3045029) |
| Intimate POV Arch | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — arched-back POV intimacy. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3045872) |
| Intimate Recoil Motion | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — recoil and settling motion; trigger `p3n15recoil`. | 74.0 MB | [![][badge-civitai]](https://civitai.red/models/3045788) |
| Ref2VA Expressions | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] | ⚠️ NSFW — facial-expression control for Ref2VA; caption words instead of a trigger. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3045690) |
| Better Hair | ![Utility][ltype-utility] | Removes frizzy hair artifacts; trigger `ha8ir`. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3038528) |
| Realistic Texture & Acting | ![Utility][ltype-utility] | Natural skin texture and more expressive acting. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3038259) |
| Fire Spread Slider | ![Utility][ltype-utility] | Controls how far fire spreads across surfaces; no trigger. | 7.5 MB | [![][badge-civitai]](https://civitai.red/models/3037872) |
| VBVR Pro V2 | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | Prompt following and object consistency for I2V / T2V. | 1.16 GB | [![][badge-civitai]](https://civitai.red/models/2497207) |
| Snow & Blizzard Slider | ![Utility][ltype-utility] | Controls snow and blizzard effects; no trigger. | 15 MB | [![][badge-civitai]](https://civitai.red/models/3035996) |
| Arrow Comet Slider | ![Utility][ltype-utility] | Controls supersonic arrow-comet VFX; no trigger. | 7.5 MB | [![][badge-civitai]](https://civitai.red/models/3034454) |
| Tail | ![Utility][ltype-utility] | Adds a tail; trigger `tailed`. | 74 MB | [![][badge-civitai]](https://civitai.red/models/3035559) |
| Content Unlock | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — lifts content restrictions. | 148 MB | [![][badge-civitai]](https://civitai.red/models/2925727) |
| Balanced Figure | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — rounder figure proportions. | 148 MB | [![][badge-civitai]](https://civitai.red/models/3004807) |
| Figure Proportions | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — fuller figure proportions; trigger `AQueensTits`. | 296 MB | [![][badge-civitai]](https://civitai.red/models/927534) |
| Intimate Closeups | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — close-up intimate detail refinement. | 284 MB | [![][badge-civitai]](https://civitai.red/models/3032284) |
| Instance Quantity Slider | ![Utility][ltype-utility] | Controls how many instances appear; no trigger. | 33 MB | [![][badge-civitai]](https://civitai.red/models/3032651) |
| Voluminous Silhouette | ![Utility][ltype-utility] | Fuller backside proportions. | 233 MB | [![][badge-civitai]](https://civitai.red/models/3009202) |
| Realistic People | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | More realistic people. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3030636) |
| Add Micro Details | ![Utility][ltype-utility] | Adds fine surface detail; trigger `addmicrodetails`. | 1.16 GB | [![][badge-civitai]](https://civitai.red/models/1377820) |
| Motion Speed Slider | ![Utility][ltype-utility] | Controls motion and action speed; no trigger. | 3.2 MB | [![][badge-civitai]](https://civitai.red/models/2985458) |
| Still Figure | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — still, passive figure for T2V / I2V. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3004560) |
| Defined Silhouette | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — defined lower-body silhouette. | 233 MB | [![][badge-civitai]](https://civitai.red/models/3022599) |
| BFS Face Swap | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | Face and head replacement for Ref2VA. | 77 MB | [![][badge-civitai]](https://civitai.red/models/2027766) |
| Natural Face & Speech | ![Utility][ltype-utility] | Natural facial motion with clear speech. | 296 MB | [![][badge-civitai]](https://civitai.red/models/2925394) |
| Hellfire Wheel Slider | ![Utility][ltype-utility] | Controls hellfire wheel and molten-ground VFX; v1.1 build; no trigger. | 14.9 MB | [![][badge-civitai]](https://civitai.red/models/3028210) |
| MMH3 Realism Slider V2 | ![Utility][ltype-utility] | Skin-realism slider; V1 needs HyperFlow H3 Flash, V2 also covers stock H3. | 2.6 MB · 71.1 MB | [![][badge-civitai]](https://civitai.red/models/3041489) |
| Progressive Acceleration Slider | ![Utility][ltype-utility] | Controls gradual acceleration in motion; no trigger. | 2.6 MB | [![][badge-civitai]](https://civitai.red/models/2994324) |
| Firm Figure & Massage | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — firmer figure with massage motion. | 296 MB | [![][badge-civitai]](https://civitai.red/models/3044932) |
| CROWN Perfect Hands | ![Utility][ltype-utility] | Cleaner hands, eye catchlights and anatomy; trigger `crown_perfect_hands_eyes`. | 910 MB | [![][badge-civitai]](https://civitai.red/models/3044609) |
| Intimate Anatomy Detail | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] | ⚠️ NSFW — refines close-up intimate anatomy detail. | 284.5 MB | [![][badge-civitai]](https://civitai.red/models/3046189) |
| Freeze Speed Slider | ![Utility][ltype-utility] | Controls freeze-effect propagation speed; no trigger. | 7.5 MB | [![][badge-civitai]](https://civitai.red/models/3037872) |
| Movement Amplitude Slider | ![Utility][ltype-utility] | Controls movement amplitude and limb extension; no trigger. | 0.2 MB · 1.6 MB | [![][badge-civitai]](https://civitai.red/models/2996313) |
| Combat Semantic Bridge | ![Utility][ltype-utility] | Combat-action semantics; no trigger. | 16.1 MB | [![][badge-civitai]](https://civitai.red/models/3045190) |
| X-Ray Skeleton Flash | ![Utility][ltype-utility] | X-ray skeleton flash on impact; no trigger. | 29.9 MB | [![][badge-civitai]](https://civitai.red/models/3047895) |
| Invisible People | ![Utility][ltype-utility] | Removes people from a video while keeping the timeline; trigger `vfx_edit:`. | 1.7 GB | [![][badge-civitai]](https://civitai.red/models/3046245) |
| Unblinking | ![Utility][ltype-utility] | Keeps eyes open without blinking; trigger `UN8L1Nk1NG`. | 31.3 MB | [![][badge-civitai]](https://civitai.red/models/3049239) |
| Fuuka Yamagishi Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Fuuka Yamagishi (Persona 3). | 142 MB | [![][badge-civitai]](https://civitai.red/models/3035085) |
| Rise Kujikawa Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Rise Kujikawa (Persona 4). | 142 MB | [![][badge-civitai]](https://civitai.red/models/3035078) |
| Sadayo Kawakami Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Sadayo Kawakami (Persona 5). | 142 MB | [![][badge-civitai]](https://civitai.red/models/3035059) |
| Tae Takemi Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Tae Takemi (Persona 5). | 142 MB | [![][badge-civitai]](https://civitai.red/models/3035050) |
| Mimosa Vermillion Voice | ![Audio][ltype-audio] | Audio-only English voice of Mimosa Vermillion (Black Clover). | 148 MB | [![][badge-civitai]](https://civitai.red/models/3035038) |
| Tifa Lockheart Voice | ![Audio][ltype-audio] | Audio-only English voice of Tifa Lockheart (FF7). | 148 MB | [![][badge-civitai]](https://civitai.red/models/3032646) |
| Yuffie Kisaragi Voice | ![Audio][ltype-audio] | Audio-only English voice of Yuffie Kisaragi (FF7). | 142 MB | [![][badge-civitai]](https://civitai.red/models/3040101) |
| Naoto Shirogane Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Naoto Shirogane (Persona 4). | 142 MB | [![][badge-civitai]](https://civitai.red/models/3044646) |
| Kasumi Yoshizawa Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Kasumi Yoshizawa (Persona 5). | 142 MB | [![][badge-civitai]](https://civitai.red/models/2930060) |
| Yukari Takeba Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Yukari Takeba (Persona 3). | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/3046276) |
| Mitsuru Kirijo Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Mitsuru Kirijo (Persona 3). | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/3046289) |
| Aigis Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Aigis (Persona 3). | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/3046295) |
| Kotone Shiomi Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Kotone Shiomi (Persona 3). | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/3046300) |
| Elizabeth Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Elizabeth (Persona 3). | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/3046304) |
| Margaret Voice | ![Audio][ltype-audio] | Audio-only Japanese voice of Margaret (Persona 4). | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/3046381) |
| Female Accents | ![Audio][ltype-audio] | Regional accent voices; triggers are the accent names (Utah, Atlanta, New Jersey, Liverpool, Minnesota, Texas, Cajun, Essex, Valley Girl, Quebecois). | 74.2–296.5 MB | [![][badge-civitai]](https://civitai.red/models/3047714) |
| Intimate Finale (MiniMax H3) | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — intimate close-up action sequence in T2V, I2V and Ref2V. | 71.2 MB | [![][badge-civitai]](https://civitai.red/models/3054740) |
| Male Anatomy Detail (H3) | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — improves male anatomical detail; strength 0.60–1.00. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3054540) |
| Kinetic Sakuga | ![Style][ltype-style] | Dynamic action-animation style with motion trails and impact effects; trigger `kinetic_sakuga2`. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3054508) |
| Jet Black Purifier Slider | ![Utility][ltype-utility] | Keeps black garments and armor a deep matte black under strong color spill. | 11.6 MB | [![][badge-civitai]](https://civitai.red/models/3049801) |
| Violet Mercer | ![Character][ltype-character] | Original slime-girl character by Miko Goblin. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/2733186) |
| Curvy Neighbor | ![Character][ltype-character] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — curvy middle-aged neighbor character. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3053989) |
| Large Adult Prop | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — large adult prop for adult scenes. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/1442486) |
| Clear Chair Plushie Crush | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — recreates the viral clear-chair plushie crush trend. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3053062) |
| 3D World | ![Style][ltype-style] | Wireframe mesh style with visible topology over a 3D-render look; trigger `3DWorld`. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/358801) |
| Anime Intimate Close-Up | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — anime-style intimate close-up sequences. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3053642) |
| Thai Woman (chr_mth) | ![Character][ltype-character] | Thai woman character; trigger `Meaw`. | 142.3 MB | [![][badge-civitai]](https://civitai.red/models/2317655) |
| Tanja (Draenei Character) | ![Character][ltype-character] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — blue-skinned Draenei character with body and voice adapters. | 147.9 MB (2 files) | [![][badge-civitai]](https://civitai.red/models/3052013) |
| Armpit Hair Detail | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — natural-looking armpit hair detail; trigger `H4iry`. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3051450) |
| Intimate Close-Up (Solo) | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — close-up intimate solo action; best in Ref2V or with a first frame. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3051965) |
| Nick Wilde (Zootopia) | ![Character][ltype-character] | Zootopia fox character for Ref2V; four checkpoints. | 147.9 MB (4 files) | [![][badge-civitai]](https://civitai.red/models/3051609) |
| Zaynab Von Vergin | ![Character][ltype-character] | Fictional Oxford-aristocracy woman character. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3051201) |
| Rear Position (MiniMax) | ![Motion][ltype-motion] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — rear-position intimate motion. | 145.3 MB | [![][badge-civitai]](https://civitai.red/models/3051148) |
| Maggie Thompson | ![Character][ltype-character] | Original grem aircraft-mechanic character. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3050512) |
| Nyarlith | ![Character][ltype-character] | Original eldritch tentacled character. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/2912301) |
| Doctor Penny | ![Character][ltype-character] | Original plague-doctor persona character; v2 improves voice. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/2857823) |
| Sister Hazel | ![Character][ltype-character] | Original chipmunk nun character. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/2849433) |
| Nostalgic Low Poly Style | ![Style][ltype-style] | Retro low-poly / PS1-N64 game look; trigger `nlpstyle`. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3070105) |

#### H3-Image LoRAs

LoRAs for the **image-only** H3-Image builds ([P-H3-Image](https://huggingface.co/PrunaAI/P-H3-Image), [P-H3-Image-Comfy](https://huggingface.co/PrunaAI/P-H3-Image-Comfy)) rather than the video transformer. ⚠️ Not drop-in video-H3 adapters.

| Name | Type | Description | Size | Download |
| :--- | :---: | :--- | :---: | :---: |
| WHISK FACE | ![Character][ltype-character] | Whiskered-face character; trigger `whiskface`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3046432) |
| WHISK FACE Black | ![Character][ltype-character] | Dark-variant whiskered-face character; trigger `whiskface-black`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3046443) |
| CROWN Influencer Portrait | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — polished influencer-portrait look; trigger `dy_chunyu_yujie`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3047887) |
| Blender 3D Render Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] | ⚠️ NSFW — polished 3D-render look; trigger `A 3d render`. | 142.4 MB | [![][badge-civitai]](https://civitai.red/models/3049318) |
| Zenith (Furry Wolf) | ![Character][ltype-character] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — furry wolf character for H3 Image. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3054904) |
| Natural Proportions | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — natural bust proportions for H3 Image. | 284.5 MB | [![][badge-civitai]](https://civitai.red/models/2904630) |
| Realistic Female Anatomy | ![Utility][ltype-utility] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — realistic female anatomy for H3 Image. | 284.4 MB | [![][badge-civitai]](https://civitai.red/models/3054468) |
| Rurudo Style | ![Style][ltype-style] | Flat anime-color illustration style for H3 Image. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3054448) |
| Woodland Camo BDU | ![Character][ltype-character] | Woodland-camo uniform; trigger `Woodland Camo BDU`. Also reported to work in H3 video. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/3054134) |
| Sweet Butter Cookie Style | ![Style][ltype-style] ![NSFW][ltype-nsfw] |  ⚠️ NSFW — turns photos or renders into a cookie-like style while keeping the composition. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3035952) |
| DC Dark Fantasy Style 4 | ![Style][ltype-style] | Dark-fantasy, grainy retro look for H3 Image; trigger `dcd@rkf@ntsy`. | 295.8 MB | [![][badge-civitai]](https://civitai.red/models/2993912) |
| D41Z3N | ![Style][ltype-style] | Style LoRA for H3 Image; trigger `D41Z3N`. | 147.9 MB | [![][badge-civitai]](https://civitai.red/models/3086227) |
| Image Character Swap (by Color) | ![Utility][ltype-utility] | H3 Image: swaps up to 3 color-marked people in a still; automatic, no trigger. | 71.5 MB · 150.5 MB | [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_image_character_swap_multiple_by_color_fro_v0.1.safetensors) ┊ [![][gh-Alissonerdx]](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_image_character_swap_multiple_by_color_fro_v0.1_alternative.safetensors) |

### ▣ RefMods

Per-character **reference bundles** for H3's omni-reference mode — tiny extracted safetensors that stand in for heavy reference inputs, consumed through the [MiniMaxH3Mod](https://github.com/Luisacaotica/ComfyUI-MiniMaxH3Mod) node (see [Nodes](#nodes)) and assemblable with [refmodBuilder](https://github.com/cyberworm1/refmodBuilder). These are **not** DiT LoRAs: most files run 0.5–3.5 MB, far below any rank-N H3 adapter.

| Name | Type | Description | Size | Download |
| :--- | :---: | :--- | :---: | :---: |
| RefMods — 7 characters | ![Character][ltype-character] | Seven per-character RefMods (Arnold Schwarzenegger, Chris Farley, John Candy, Stewie, Wayne Campbell, Worf, Yoda), each a visual + audio pair. No trigger words, strengths or usage instructions published. Apache-2.0. | 1.9–3.5 MB + 26–92 kB per character | [![][gh-SexGod1979]](https://huggingface.co/SexGod1979/MiniMax-H3-refmods) |
| RefMods (25 chars) | ![Character][ltype-character] | ⚠️ **Undocumented — no model card beyond two lines.** 25 per-character RefMods, 0.5–1.1 MB each — far too small for DiT LoRAs, so tiny reference modules rather than rank-N adapters. | 0.5–1.1 MB | [![][gh-Gonzaluigi]](https://huggingface.co/Gonzaluigi/minimax-h3-refmods) |
| Bunny characters pack (Anne Bonny) | ![Character][ltype-character] | Anne Bonny (Assassin's Creed) per-character RefMod bundle; document the standard reference phrase `<Subject 1> is the woman from <Video 1>`. | 1.5 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/Bunny%20H3%20Character%20RefMod%20Collection%20Anne%20Bonny%20Assassin%27s%20Creed%20-%20MinimaxH3.safetensors) |
| Bunny characters pack (Catwoman) | ![Character][ltype-character] | Catwoman (Batman Arkham) per-character RefMod bundle. | 1.6 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/Bunny%20H3%20Character%20RefMod%20Collection%20Catwoman%20Batman%20Arkham%20-%20MinimaxH3.safetensors) |
| Bunny characters pack (Harley Quinn) | ![Character][ltype-character] | Harley Quinn per-character RefMod bundle. | 1.2 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/Bunny%20H3%20Character%20RefMod%20Collection%20Harley%20Quinn%20-%20MinimaxH3.safetensors) |
| Bunny characters pack (Iris) | ![Character][ltype-character] | Iris (Witcher 3) per-character RefMod bundle. | 1.5 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/Bunny%20H3%20Character%20RefMod%20Collection%20Iris%20Witcher%203%20-%20MinimaxH3.safetensors) |
| Bunny characters pack (Kassandra) | ![Character][ltype-character] | Kassandra (Assassin's Creed) per-character RefMod bundle. | 1.5 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/Bunny%20H3%20Character%20RefMod%20Collection%20Kassandra%20Assassin%27s%20Creed%20-%20MinimaxH3.safetensors) |
| Bunny characters pack (Lucy Baldwin) | ![Character][ltype-character] | Lucy Baldwin (Assassin's Creed) per-character RefMod bundle. | 1.4 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/Bunny%20H3%20Character%20RefMod%20Collection%20Lucy%20Baldwin%20Assassin%27s%20Creed%20-%20MinimaxH3.safetensors) |
| Aaliyah v1 | ![Character][ltype-character] | Aaliyah per-character RefMod bundle (EllaPriest45 `REFMOD/` folder). | 1.1 MB | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/resolve/main/REFMOD/minimaxh3_aaliyah_v1_refmod.safetensors) |
| Clementine RefMod | ![Character][ltype-character] | Per-character RefMod for Clementine; both editions ship the same 1.5 MB bundle. | 1.5 MB | [![][badge-civitai]](https://civitai.red/models/3033293) ┊ [![][badge-civitai]](https://civitai.red/models/3033305) |
| OrdinaryJoe RefMod | ![Character][ltype-character] | Ordinary middle-aged man RefMod; needs refmod nodes. Trigger `OrdinaryJoe`. | 1.1 MB | [![][badge-civitai]](https://civitai.red/models/2483401) |

### ▣ Collections

Multi-LoRA repositories — browsing pointers, not enumerated here. ⚠️ marks adult / NSFW tags.

| Collection | Contents | Download |
| :--- | :--- | :---: |
| Actions | ⚠️ NSFW — 359 action, gesture and expression LoRAs plus motion and utility adapters, with trigger and strength notes; a few entries mirror upstream LoRAs already listed here (BFS face/character swap, BUNNY motion repair). | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Actions/tree/main) |
| Characters | ⚠️ NSFW — 11 character LoRAs (Aunt Cass, Baldur's Gate 3 Party Pack, Judy Hopps, …) plus 7 per-character RefMod bundles (see [RefMods](#refmods)). | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Characters/tree/main) |
| Styles | ⚠️ NSFW — 110 style LoRAs (anime, digicam, adult/pin-up, …) with demo clips and trigger notes (255 files, 29.5 GB). | [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/MinimaxH3_Styles/tree/main) |
| MiniMax-H3 LoRAs | ⚠️ NSFW — mixed collection, adult-tagged. | [![][gh-Hearmeman]](https://huggingface.co/Hearmeman/minimax-h3-loras/tree/main) |
| Curated LoRAs | ⚠️ NSFW — curated styles + characters. | [![][gh-nikdevs]](https://huggingface.co/nikdevs/minimax-h3-loras) |
| LoRA mirror (110-entry catalog) | Archival mirror of H3 LoRAs — `CATALOG.md` indexes 110 entries (63.54 GB) and the live tree ships 417 weight folders; every `info.txt` names the original author. ⚠️ Not original work; 2 catalog items are paid early-access releases. Licensing travels with each original listing. | [![][gh-Alex995647]](https://huggingface.co/Alex995647/loras-minimax-h3) |
| NSFW Collection | ⚠️ NSFW — 16 Civitai-mirrored LoRAs (motion, style and adult variants), 82–597 MB; mirrors `pmczip/MiniMaxH3_LoRAs`. | [![][gh-lynaNSFW]](https://huggingface.co/lynaNSFW/minimaxH3_Collection) |
<p id="nodes" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ ComfyUI Nodes

| Node | Author | Category | Description |
| :--- | :--- | :---: | :--- |
| [MiniMax H3 Hybrid Cond](https://github.com/kitsune123150/minimax-h3-hybrid-cond) | kitsune123150 | ![Conditioning][cat-cond] | Hybrid R2V + I2V conditioning in one payload, AV latent with native audio. |
| [H3-Multishot](https://github.com/jlucasmcrell/ComfyUI-H3-Multishot) | jlucasmcrell | ![Conditioning][cat-cond] | N chained shots from one script, seam-clean master; keyframes anywhere. |
| [H3-Multishot-Advance](https://github.com/KursatAs/ComfyUI-H3-Multishot-Advance) | KursatAs | ![Conditioning][cat-cond] | Multishot fork with a persistent shot cache that survives restarts. |
| [MiniMax H3 Director](https://github.com/seesee75-commits/ComfyUI-MiniMaxH3-Director) | seesee75-commits | ![Conditioning][cat-cond] | Storyboard timeline: drag media on tracks, trim, prompt per shot, chain takes. |
| [DNNodes](https://github.com/ljxdn/ComfyUI-DNNodes) | ljxdn | ![Conditioning][cat-cond] | Asset cards to Director groups, and back; reference numbering preserved. |
| [MiniMax H3 Image Studio](https://github.com/astropuzzo/ComfyUI-MiniMax-H3-Image-Studio) | astropuzzo | ![Conditioning][cat-cond] | Image-first H3: T2I, I2I, reference editing, resolution up to 64 MP. |
| [MiniMaxH3-Easy](https://github.com/nkxx188/ComfyUI-MiniMaxH3-Easy) | nkxx188 | ![Conditioning][cat-cond] | One node for T2V, I2V, first/last-frame and reference video. |
| [AICG3D](https://github.com/JGRFW/comfyui-AICG3D) | JGRFW | ![Conditioning][cat-cond] | H3 workbench: media library, LoRA slots, prompt templates, AICG sampler. |
| [H3 Motion Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) | NikoDemon80 | ![Conditioning][cat-cond] | Chain clips so motion and audio carry across the cut. |
| [H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) | seitanism | ![Conditioning][cat-cond] | Motion Context plus MultiRef, latent masking, V2V motion transfer, chaining. |
| [MiniMax H3 Motion Director](https://github.com/j955229/ComfyUI-MiniMax-H3-Motion-Director) | j955229 | ![Conditioning][cat-cond] | Multi-segment director: AIMixer timeline plus Motion Context chaining. |
| [H3 Conditioning Cache](https://github.com/HEEEeeeeN/ComfyUI-H3-Conditioning-Cache) | HEEEeeeeN | ![Conditioning][cat-cond] | Caches conditioning across shots and batch-generates episodes. |
| [MAINodes](https://github.com/matlowai/ComfyUI-MAINodes) | matlowai | ![Conditioning][cat-cond] | Contact-sheet diffusion (five views) plus a Motion Lab de-rope pass. |
| [Fantastic MiniMax H3 Prompt Builder](https://github.com/Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder) | Adudeguyman | ![Prompt][cat-prompt] | Fillable prompt templates per H3 mode with live rule checking. |
| [MiniMax-H3 Prompt Enhancer T8](https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8) | T8mars | ![Prompt][cat-prompt] | Multimodal prompt enhancer (text, image, video) for every H3 mode. |
| [MiniMaxH3 LatentUpscaler](https://github.com/Tr1dae/ComfyUI-MiniMaxH3_LatentUpscaler) | Tr1dae | ![Upscaling][cat-upscale] | Two-pass latent spatial upscaling with re-noised video and audio. |
| [Video Tiler](https://github.com/maDcaDDie2000/comfyui-video-tiler) | maDcaDDie2000 | ![Upscaling][cat-upscale] | Tiled video/image upscaling with overlap and feather blending, disk-backed. |
| [H3 Latent Upscaler (Mamad8)](https://github.com/mamad8c/ComfyUI-H3-Latent-Upscaler-Mamad8) | mamad8c | ![Upscaling][cat-upscale] | Fast move of a clean H3 latent onto a 2x larger spatial grid. |
| [MiniMaxH3 Frame Infill](https://github.com/red-polo/ComfyUI-MiniMaxH3FrameInfill) | red-polo | ![Conditioning][cat-cond] | Regenerate any frame range of an existing H3 video. |
| [SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton) | kijai | ![Acceleration][cat-accel] | Triton SolAttention kernel for ComfyUI. |
| [sol-attn](https://github.com/Saganaki22/ComfyUI-sol-attn) | Saganaki22 | ![Acceleration][cat-accel] | Zero-copy Sol-Attn with scheduled tau and feed-forward chunking. |
| [VDN-H3](https://github.com/Saganaki22/ComfyUI-VDN-H3) | Saganaki22 | ![Acceleration][cat-accel] | Video DeltaNet as runtime patches; cost scales linearly with clip length. |
| [VELA-H3](https://github.com/Speach1sdef178/ComfyUI-VELA-H3) | Speach1sdef178 | ![Acceleration][cat-accel] | Trajectory-aware execution layer over VDN-H3: mixed exact/approximate attention per block. Needs the separate VDN checkpoint. |
| [Viggle-Animate-H3](https://github.com/Saganaki22/ComfyUI-Viggle-Animate-H3) | Saganaki22 | ![Conditioning][cat-cond] | Nodes for the Viggle-Animate ref2va finetune (character replacement). |
| [Spectrum MiniMax H3](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) | xmarre | ![Acceleration][cat-accel] | Spectral forecasting skips selected transformer evaluations. |
| [MiniMax-H3-RefDelta-Solver](https://github.com/xmarre/ComfyUI-MiniMax-H3-RefDelta-Solver) | xmarre | ![Acceleration][cat-accel] | ER-SDE-derived sampler and scheduler for the fused r1024 checkpoint. |
| [Herrgotts-H3-Infinite-Continuation-Suite](https://github.com/HerrgottMargott/Herrgotts-H3-Infinite-Continuation-Suite) | HerrgottMargott | ![Conditioning][cat-cond] | Video continuation across segments with crossfade and audio de-click. |
| [MiniMaxH3-Cache](https://github.com/lihaoyun6/ComfyUI-MiniMaxH3-Cache) | lihaoyun6 | ![Acceleration][cat-accel] | EasyCache-style transformer block cache reused across timesteps. |
| [H3VAE_TRT](https://github.com/lihaoyun6/ComfyUI-H3VAE_TRT) | lihaoyun6 | ![Acceleration][cat-accel] | Compile the H3 ONNX VAE to TensorRT for faster encode/decode. |
| [H3 CrispVAE](https://github.com/dheeai/ComfyUI-H3-CrispVAE) | dheeai | ![Acceleration][cat-accel] | Loader and decode nodes for CrispVAE weights; stock Load VAE skips the anchor and detail heads. |
| [MiniMax H3 Block Cache T8](https://github.com/T8mars/comfyui-minimax-h3-blockcache-T8) | T8mars | ![Acceleration][cat-accel] | F1B0 block cache skips up to 49 of 50 blocks per step. |
| [TE-Speed-MiniMaxH3-OSS](https://github.com/HELPMEEADICE/TE-Speed-MiniMaxH3-OSS) | HELPMEEADICE | ![Acceleration][cat-accel] | Block-cache accelerator for the H3 DiT loop, about 45% faster. |
| [MiniMaxH3 Dual-Clock Euler Sampler](https://github.com/shuaixn/ComfyUI-MiniMaxH3DualClockSampler) | shuaixn | ![Acceleration][cat-accel] | Separate video and audio schedules fix Turbo audio crackle at 4 steps. |
| [H3-AudioRefine](https://github.com/Adudeguyman/ComfyUI-H3-AudioRefine) | Adudeguyman | ![Acceleration][cat-accel] | Audio-only refinement pass over a frozen video latent. |
| [MiniMax-H3-PDD-Acc](https://github.com/Jalen-Brunson/ComfyUI-MiniMax-H3-PDD-Acc) | Jalen-Brunson | ![Acceleration][cat-accel] | Loads the alibaba-pai PDD 8-step LoRAs with the head bank others drop. |
| [ComfyUI-PTD](https://github.com/vita-epfl/PTD-inference) | vita-epfl | ![Acceleration][cat-accel] | PTD inference for MiniMax-H3; needs `pip install -e` next to the clone. |
| [ComfyUI-MiniMaxH3-PTD](https://huggingface.co/taobao-content-ai/MiniMax-H3-PTD-LoRAs/tree/main/comfyui_node/ComfyUI-MiniMaxH3-PTD) | taobao-content-ai | ![Acceleration][cat-accel] | Loader for the 8- and 4-hop PTD checkpoints; requires ComfyUI-PTD. |
| [ComfyUI-FeiHou-Easy-H3](https://github.com/FX-FeiHou/ComfyUI-FeiHou-Easy-H3) | FX-FeiHou | ![Acceleration][cat-accel] | Loader for the Remix checkpoints. |
| [ComfyUI-DMAD](https://github.com/Yzmblog/DMAD/tree/main/comfyui/ComfyUI-DMAD) | ZhengmingYu | ![Acceleration][cat-accel] | DMAD sampler and sigma nodes for the 4-step DMAD students. |
| [minimax-h3-mlx](https://github.com/mrbizarro/minimax-h3-mlx) | mrbizarro | ![Port][cat-port] | Apple Silicon MLX port of the full H3 pipeline. |
| [ClipProj](https://github.com/nicolab28/ComfyUI-ClipProj) | nicolab28 | ![Port][cat-port] | Swap the 15.7 GB text encoder for a 5.2 GB projected one. |
| [MiniMax H3 Contex Loop](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Contex-Loop) | ethanfel | ![Conditioning][cat-cond] | Scene-by-scene production loop with checkpoints and seamless joins. |
| [H3-Prompt-IDE](https://github.com/ethanfel/ComfyUI-H3-Prompt-IDE) | ethanfel | ![Prompt][cat-prompt] | VS Code-style H3 prompt editor with strict section validation. |
| [MiniMax H3 LongMedia](https://github.com/vizart-vj/ComfyUI-MiniMax-H3-LongMedia) | vizart-vj | ![Acceleration][cat-accel] | Single-pass long video with streamed attention and VRAM guards. |
| [MiniMaxH3 Hybrid Loader](https://github.com/scottmudge/ComfyUI_MinimaxH3HybridLoader) | scottmudge | ![Port][cat-port] | Merge selected tensor groups from a ref2va overlay onto an fl2va base. |
| [MiniMax H3 Legacy Audio Sampling](https://github.com/starsFriday/ComfyUI-MiniMax-H3-LegacySampling) | starsFriday | ![Acceleration][cat-accel] | Restores pre-0.31 audio sampling after a ComfyUI upgrade. |
| [FastH3Patcher](https://github.com/Nynxz/ComfyUI-FastH3Patcher) | Nynxz | ![Acceleration][cat-accel] | Run FastVideo FastH3 on the fl2va checkpoint you already have. |
| [H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | Carasibana | ![Face Refine][cat-face] | Repair and enhance faces in generated H3 frames. |
| [H3-Relight (bruxosdovfx)](https://github.com/NyckM/H3-Relight-Minimax-ComfyUI) | NyckM | ![Prompt][cat-prompt] | Light rig that compiles a lighting reference and prompt for H3 Edit. |
| [MiniMaxH3Mod](https://github.com/Luisacaotica/ComfyUI-MiniMaxH3Mod) | Luisacaotica | ![Conditioning][cat-cond] | Reuse references as tiny extracted safetensors instead of heavy inputs. |
| [MiniMax H3 Extender](https://github.com/tritant/ComfyUI_MiniMax_H3_Extender) | tritant | ![Conditioning][cat-cond] | Chain clips into one continuous sequence, motion and audio preserved. |
| [Minimax-H3-Extender (pmhaidn)](https://github.com/pmhaidn/ComfyUI-Minimax-H3-Extender) | pmhaidn | ![Conditioning][cat-cond] | Video plus phase-locked audio extension with seam smoothing. |
| [ALLinONE MiniMaxH3](https://github.com/LeonQ8/ComfyUI-ALLinONE-MinimaxH3) | LeonQ8 | ![Conditioning][cat-cond] | T2V, I2V, R2V, audio drive, keyframes, extend, chain and upscale in one node. |
| [Qwen H3 Prompt](https://github.com/chflame163/ComfyUI_Qwen_H3_Prompt) | chflame163 | ![Prompt][cat-prompt] | Offline Qwen GGUF writes the H3 prompt from your references. |
| [OpenH3-IR](https://github.com/ruashots/open-h3-ir) | ruashots | ![Prompt][cat-prompt] | Compiles plain language into a validated six-section H3 brief. |
| [Vision Prompt Composer](https://github.com/gabxav/ComfyUI-Vision-Prompt-Composer) | gabxav | ![Prompt][cat-prompt] | Compose one prompt text from up to eight image references. |
| [MiniMax H3 Latent Upscaler](https://github.com/LBH-123-AI/ComfyUI_Minimax_h3_latent_Upscaler) | LBH-123-AI | ![Upscaling][cat-upscale] | 1x-4x neural latent upscaling that skips the VAE round-trip. |
| [MMH3-UltimateUpscale](https://github.com/bbaudio-2025/Comfyui-MMH3-UltimateUpscale) | bbaudio-2025 | ![Upscaling][cat-upscale] | Tiled and chunked resampling pass under a tight VRAM ceiling. |
| [MiniMax H3 Studio](https://github.com/thaakeno/ComfyUI-MiniMax-H3-Studio) | thaakeno | ![Conditioning][cat-cond] | H3 image workflow: T2I, I2I, reference editing, face refine, benchmarks. |
| [MiniMax H3 Sampler Unlimited](https://github.com/hradec/ComfyUI-MiniMax-H3-Sampler-Unlimited) | hradec | ![Acceleration][cat-accel] | Chunked sampler for over 15 s of video and 2K on about 16 GB VRAM. |
| [MiniMax H3 Parallel](https://github.com/AesSedai/ComfyUI-MiniMaxH3-Parallel) | AesSedai | ![Acceleration][cat-accel] | Multi-GPU attention-head sharding for Ref2VA. |
| [MiniMax H3 SPEED](https://github.com/StanLukuvka/ComfyUI-MiniMax-H3-SPEED) | StanLukuvka | ![Acceleration][cat-accel] | Progressive-resolution sampler: denoise coarse, then refine to full. |
| [MiniMax H3 Keyframe Offset](https://github.com/asirusasr-maker/ComfyUI-MiniMax-H3-Keyframe-Offset) | asirusasr-maker | ![Conditioning][cat-cond] | Keyframes at arbitrary frame indices, plus a text-to-audio node. |
| [MaskVidExperiments](https://github.com/drozbay/MaskVidExperiments) | drozbay | ![Conditioning][cat-cond] | Stable-crop video masking and inpainting without jitter. |
| [MiniMaxRefPack](https://github.com/Hearmeman24/ComfyUI-MiniMaxRefPack) | Hearmeman24 | ![Prompt][cat-prompt] | Manage all 18 Ref2VA references from one node; writes the prompt. |
| [H3-LongVideos](https://huggingface.co/Smite79/MiniMax-H3-Longvideos) | Smite79 | ![Conditioning][cat-cond] | Script-to-long-video chaining with continuity and audio discipline. |
| [H3 ResCascade](https://github.com/tazmannner/ComfyUI-H3-ResCascade) | tazmannner | ![Upscaling][cat-upscale] | Render at 1 MP, then hires-refine to 1080p/1440p and keep the take. |
| [Tessera](https://github.com/hashu786/ComfyUI-Tessera) | hashu786 | ![Upscaling][cat-upscale] | Tiled, streamed H3 video refinement to 2K/4K/8K on one GPU; 9 nodes. MIT. |
| [Open-H3 Face Region](https://github.com/BennyDaBall930/ComfyUI-Open-H3-FaceRegion) | BennyDaBall930 | ![Face Refine][cat-face] | Face mask and region-noise nodes that keep faces through the 2K regenerate pass. Apache-2.0. |
| [Komikku](https://github.com/quinteroac/ComfyUI-Minimax-H3-Komikku) | quinteroac | ![Conditioning][cat-cond] | Turns an H3 multishot video into a manga/comic page: layout editor, panel reframing, lettering. MIT. |
| [Open Video Relight](https://github.com/fredalinlinlin/ComfyUI-OpenVideoRelight) | fredalinlinlin | ![Conditioning][cat-cond] | Light-stage relighting: place lights on a sphere, a vision LM writes the prompts, H3 carries the light. MIT. |
| [Dials](https://github.com/matlowai/ComfyUI-Dials) | matlowai | ![Conditioning][cat-cond] | Training-free prompt-pair steering sliders (~14 KB) for motion and mood; stacks with LoRAs. ⚠️ New work lives in MAINodes. AGPL-3.0. |
| [MotionBridge](https://github.com/powerhouse90/motionbridge) | powerhouse90 | ![Port][cat-port] | Turns H3 video into game-ready skeletal animation on any humanoid rig via NVIDIA GEM. Apache-2.0. |
| [H3 Continuity Studio](https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio) | KadoBOT | ![Conditioning][cat-cond] | Timeline studio for multi-shot sequences with visual memory across scenes and optional Story writing. ⚠️ Needs core Context Windows. MIT. |
| [SOLRICKS Upscaler](https://github.com/SOLRICKS/comfyui-solricks) | SOLRICKS | ![Upscaling][cat-upscale] | Upscales an H3 video through a latent upscaler plus an INT8 refiner; also ships anti-aliasing nodes. |
| [Banzhang All](https://github.com/alinuo666/ComfyUI-Banzhang-All) | alinuo666 | ![Conditioning][cat-cond] | Chinese-language H3 node pack: three-pass sampling, multi-segment chaining, director studio and VRAM tools. ⚠️ Chinese UI; needs a full ComfyUI restart. GPL-3.0. |
| [ComfyUI-H3-Text-Encoders](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders) | alisson-anjos | ![Prompt][cat-prompt] | Plato's Key calibration and encoder loading for Qwen / Gemma / Inkling text encoders on H3; six workflows. ⚠️ GPL-3.0. |
| [H3 Temporal Latent Upscaler](https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler) | HyRo34 | ![Upscaling][cat-upscale] | Adaptive temporal repair and joint spatial latent upscaling for H3; six workflows. |
| [BetterRef](https://github.com/yaoliliu/BetterRef) | yaoliliu | ![Conditioning][cat-cond] | Multi-character references with editable role masks for native MiniMax H3 Image. |
| [H3-ReTime](https://github.com/Alex240z/ComfyUI-H3-ReTime) | Alex240z | ![Upscaling][cat-upscale] | Temporal upscale from four images per latent to one for clearer H3 motion. |
| [H3Anim](https://github.com/Ercelcan/Comfyui-H3Anim) | Ercelcan | ![Conditioning][cat-cond] | H3 animation generation with transparency and sprite-sheet export. |
| [RAMP](https://github.com/WASasquatch/ramp-comfyui) | WASasquatch | ![Conditioning][cat-cond] | Per-reference attention strength for H3 picture, video and audio references. MIT. |
| [H3 Mask Acceleration](https://github.com/knoic/ComfyUI-H3-MaskAcceleration) | knoic | ![Acceleration][cat-accel] | Mask-aware token thinning for masked H3 video edits — skips far-background tokens in middle blocks while protecting moving subjects. No extra weights; no licence declared. |

### ▣ Special Stuff

* [MiniMax-H3-Semantic-Bridge](https://huggingface.co/speach1sdef178/MiniMax-H3-Semantic-Bridge) by speach1sdef178 - Compact (~11 MB) **conditioning-space semantic adapter** for standard H3 FL2VA text-conditioned generation, distilled from SenseNova U1.5 as semantic teacher (not needed at inference). Not a LoRA / checkpoint merge / parameter graft — it transforms native H3 conditioning before the video transformer and blends the learned representation back at controllable strength. v1 scope: FL2VA text-conditioned only (Ref2VA unsupported; reference-audio tests degraded lip-sync). Ships a ComfyUI custom node, the adapter (10.5 MB), A/B examples and training scripts. MiniMax H3 Community License.*

* [keys-heretic-MiniMax-H3 sol-engine + speed upgrades + upscaler finish — Single DGX Spark](https://github.com/drowzeys/keys-heretic-MiniMax-H3-sol-engine-more-speed-upgrades-upscaler-finish-Single-DGX-Spark) by drowzeys - One-shot recipe for MiniMax-H3 on a single NVIDIA DGX Spark (GB10, sm_121): Sol-Engine ports, Ultra-Heretic TE, Spectrum forecasting, SageAttention, 0.5 MPix generate + RealESRGAN x2 finish.

* [h3.c (h3-metal)](https://github.com/antirez/h3.c) by antirez - Native C/Metal inference engine for Apple Silicon. Prompt-to-video/audio, first/last-frame, and Ref2VA references work end-to-end on M3/M5 Max. Interactive Iris-style session. Not a ComfyUI node — standalone binary.*

* [Phosphene](https://github.com/mrbizarro/Phosphene) by mrbizarro - Free **Mac app (Apple Silicon, MLX)** for local MiniMax-H3 FL2VA video with native audio — text / first-frame / first-and-last-frame to video, 5–15 s, live preview while it renders, alongside LTX-2.5, FLUX and music. One installer (or via [Pinokio](https://pinokio.co)), no terminal. Also ships the first Mac port of **[Pika H3 Flex](https://huggingface.co/Pika-Labs/Pika-H3-Flex)** (6-step renoise adapter) as a preview — MLX weights at [Mrbizarro/Pika-H3-Flex-MLX](https://huggingface.co/Mrbizarro/Pika-H3-Flex-MLX); measured on M4 Max 64 GB: 1024×576 5 s in 16 min vs 36.5 min for base H3 at 15 steps. Ref2VA not yet ported. MiniMax H3 Community License for the weights. Not a ComfyUI node — standalone app.

* [h3-ops](https://github.com/quantz8a/h3-ops) by quantz8a - Local ops companion for [antirez/h3.c](https://github.com/antirez/h3.c) on Apple Silicon: `h3ctl doctor` / GPU lock, ContextDoc CIR (`compile`/`validate`/`revise`), presets, and honest HD labels (`native` / `upscale_*` / optional cloud 2K). MIT. Not a ComfyUI node — standalone CLI.*

* [h3-webui](https://github.com/AntaresAlice/h3-webui) by AntaresAlice - Self-hosted video-generation **web UI** on ComfyUI + MiniMax-H3: merged 3-view interface (Chat / Overview / Studio), workspaces, history, real step-level progress (WebSocket→SSE), reference reuse, and video continuation. Native H3 audio out; Turbo-LoRA auto-match. Front end native JS + aiohttp backend; MIT. Not a ComfyUI node — wraps your existing ComfyUI instance.*

* [ComfyMax](https://github.com/danielveresbelgium/comfymax) by danielveresbelgium - Local Windows **Streamlit front-end for preparing and reviewing H3 renders** — a Scene Builder plus LM Studio integration to turn a scene idea into a structured six-section H3 prompt, a searchable Prompt Library, a Video Gallery, and a Workflow Mapper with text-only and 1–9 reference-image mappings. Requires Windows 64-bit Python 3.11 and a working ComfyUI. Not a ComfyUI node — standalone companion app.

* [Omni-Rewriter](https://github.com/WayneJin0918/Omni-Rewriter) by WayneJin0918 - Open agentic prompt-expansion (PE) harness for image/video generation: everyday intent → validated, model-ready prompts via a bounded AI-agent loop (Analyze → Draft → Validate → Repair → Render). Current video profile is MiniMax-H3; ships a CLI (`omni-rewriter expand`) + HTTP server, deterministic PE validation, and a reusable CI lint Action. Apache-2.0. Not a ComfyUI node — standalone tool.*

* [H3 Higgsfield](https://github.com/underworldhistory1-ctrl/minimax-h3-higgsfield) by underworldhistory1-ctrl - Independent **video-studio UI** for MiniMax H3 with native audio — a ComfyUI instance runs behind the page while you work with scenes, named references, render settings, a queue and a video library instead of a node canvas. Three modes: Text → FL2VA, Frames (start/end image) → FL2VA, References (`@name` images, video or audio) → Ref2VA. Uploaded reference clips are converted to 24 fps. Windows and Linux installers; needs room for ~63.4 GB of H3 weights. MIT. Not a ComfyUI node — standalone front-end, and not affiliated with Higgsfield.

* [refmodBuilder](https://github.com/cyberworm1/refmodBuilder) by cyberworm1 - Native **PySide6/Qt desktop app** that builds H3 **reference packages** (one per character / asset / location) from images, video and audio; each member is encoded through the upstream RefMod nodes and packed into one **v5 safetensors bundle**. Full Reference or Compressed (16×16 grid) variants. Requires Linux, Python 3.11+, FFmpeg and a **local ComfyUI** with native H3 plus [MiniMaxH3Mod](https://github.com/Luisacaotica/ComfyUI-MiniMaxH3Mod). Ships an optional **stdio MCP server** so agents can drive the same project library. ⚠️ Compressed quality and live audio-reference encoding are not yet validated, and pre-existing RefMods cannot be imported. No license declared. Not a ComfyUI node — standalone app.

* **MiniMax-H3-Prompt-Rewriter-LoRA-8B** — PEFT LoRA adapter on Qwen3-VL-8B-Instruct ([lightx2v](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-LoRA-8B)) that turns short user requests into production-oriented MiniMax-H3 audio-video prompts — structured shot timeline, synchronized physical/ambient sound, and music guidance. Covers T2VA / I2VA / L2VA / FL2VA (text + keyframe-conditioned); Ref2VA not supported. GGUF quants ([pytraveler](https://huggingface.co/pytraveler/MiniMax-H3-Prompt-Rewriter-LoRA-8B-GGUF)) run under llama.cpp against a quantized multimodal Qwen3-VL-8B-Instruct and ship a [ComfyUI node](https://github.com/pytraveler/MiniMax-H3-Prompt-Rewriter-ComfyUI).

  | Format | Precision | Size | Download |
  | :--- | :---: | :---: | :--- |
  | PEFT adapter | ![fp32][badge-fp32] | 2.79 GB | [![][gh-lightx2v]](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-LoRA-8B/resolve/main/adapter_model.safetensors) |
  | GGUF | ![F16][badge-fp16] | 1.30 GB | [![][gh-pytraveler]](https://huggingface.co/pytraveler/MiniMax-H3-Prompt-Rewriter-LoRA-8B-GGUF/resolve/main/MiniMax-H3-Prompt-Rewriter-LoRA-8B-F16.gguf) |
  | GGUF ★ | ![Q8_0][badge-Q8_0] | 0.69 GB | [![][gh-pytraveler]](https://huggingface.co/pytraveler/MiniMax-H3-Prompt-Rewriter-LoRA-8B-GGUF/resolve/main/MiniMax-H3-Prompt-Rewriter-LoRA-8B-Q8_0.gguf) |

  *★ Q8_0 recommended for most setups.*

* **MiniMax-H3-Prompt-Rewriter-Qwen3.5-9B-Ref2VA** ([lightx2v](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-Qwen3.5-9B-Ref2VA)) — full SFT of Qwen3.5-9B for Ref2VA (image / video / audio references accepted), served via **vLLM** (`vllm_server.sh` + `post_vllm.py`). 4 shards + MTP (18.0 GiB), 32K-token context, 16K-token output. Apache-2.0. Also ships `VIDEO_PROMPT_WRITING_GUIDE_ref_en.md`.

* **MiniMax-H3-Prompt-Rewriter-Qwen3.5-9B-FL2VA** ([lightx2v](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-Qwen3.5-9B-FL2VA)) — text-only + optional first/last frame FL2VA twin of the 9B Ref2VA rewriter, same vLLM serving. 4 shards + MTP (18.0 GiB). Apache-2.0.

* **MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-Ref2VA** ([lightx2v](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-Ref2VA)) — 27B Ref2VA rewriter, vLLM served. 12 shards + MTP (51.8 GiB). ⚠️ No `LICENSE` file shipped in the repo.

* **MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-FL2VA** ([lightx2v](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-FL2VA)) — 27B FL2VA twin (12 shards, no MTP, 51.0 GiB), text + optional first/last frame. ⚠️ No `LICENSE` file shipped in the repo.

* **Gemma4-H3-Prompt-Extend (12B & E4B)** ([Wuli-art](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend)) — Gemma4 prompt rewriter for H3 FL2VA / Ref2VA; 12B-IT, 12B-IT Abliterated and E4B-IT builds. ⚠️ Needs separate ComfyUI workflows, not a drop-in text encoder. Apache-2.0.

  | Format | Precision | Size | Download |
  | :--- | :---: | :--- | :--- |
  | 12B · BF16 | ![bf16][badge-bf16] | 22.31 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_12b_h3_pe_bf16.safetensors) |
  | 12B · FP8 | ![fp8][badge-fp8] | 12.11 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_12b_h3_pe_fp8_scaled.safetensors) |
  | 12B · INT8 | ![int8][badge-int8] | 12.13 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_12b_h3_pe_int8.safetensors) |
  | 12B Abliterated · BF16 | ![bf16][badge-bf16] | 22.31 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_12b_it_Abliterated_h3_pe_bf16.safetensors) |
  | 12B Abliterated · FP8 | ![fp8][badge-fp8] | 12.11 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_12b_it_Abliterated_h3_pe_fp8_scaled.safetensors) |
  | 12B Abliterated · INT8 | ![int8][badge-int8] | 12.13 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_12b_it_Abliterated_h3_pe_int8.safetensors) |
  | E4B · BF16 | ![bf16][badge-bf16] | 14.82 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_e4b_h3_pe_bf16.safetensors) |
  | E4B · FP8 | ![fp8][badge-fp8] | 11.19 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_e4b_h3_pe_fp8_scaled.safetensors) |
  | E4B · INT8 | ![int8][badge-int8] | 11.20 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_e4b_h3_pe_int8.safetensors) |
  | E4B Abliterated · BF16 | ![bf16][badge-bf16] | 14.82 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_e4b_it_Abliterated_h3_pe_bf16.safetensors) |
  | E4B Abliterated · FP8 | ![fp8][badge-fp8] | 11.19 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_e4b_it_Abliterated_h3_pe_fp8_scaled.safetensors) |
  | E4B Abliterated · INT8 | ![int8][badge-int8] | 11.20 GB | [![][gh-Wuli--art]](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend/resolve/main/gemma4_e4b_it_Abliterated_h3_pe_int8.safetensors) |

* **Prompt Rewriter Qwen3.8-27B Ref2VA — abliterated oQ4e quants** — 27B Ref2VA rewriter with safety refusals removed, in Apple Silicon MLX quants with the MTP head kept. ⚠️ [oMLX](https://github.com/jundot/omlx) / MLX only; not loadable in ComfyUI or vLLM. No licence file shipped.

  | Format | Precision | Size | Download |
  | :--- | :---: | :---: | :--- |
  | oQ4e · BF16 | ![oQ4e][badge-oQ4e] | 16.3 GB | [![][gh-funnygeeker]](https://huggingface.co/funnygeeker/MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-Ref2VA-heretic-oQ4e-mtp/tree/main) |
  | oQ4e · FP16 | ![oQ4e][badge-oQ4e] | 17.2 GB | [![][gh-funnygeeker]](https://huggingface.co/funnygeeker/MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-Ref2VA-heretic-oQ4e-fp16-mtp/tree/main) |

* **MiniMax-H3-Prompt-Rewriter-LoRA-Omni** — PEFT LoRA adapter on **Qwen2.5-Omni-7B** ([lightx2v](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-LoRA-Omni)) — the multimodal sibling of the 8B rewriter. Rewrites short requests *with optional image / video / audio references* into structured MiniMax-H3 audio-video prompts; covers T2AV / I2AV / L2AV / FL2AV and Ref2AV. Text-only output (`enhanced_prompt`); does not render. Apache-2.0. No GGUF variant.

* [MiniMax-H3-Single-Frame-VAE-500K](https://huggingface.co/iamkaikai/MiniMax-H3-Single-Frame-VAE-500K) by iamkaikai - Single-frame **image** decoder (VAE) for MiniMax-H3 — reconstructs, generates, and edits individual H3 frames (text-to-image, material edits, sketch→render). Use alongside the H3 video VAE for image-only work; `minimax_h3_single_frame_decoder_500k.safetensors` (≈9.69 GB).

* [MiniMax-H3-Fun-Controlnet-Union](https://huggingface.co/alibaba-pai/MiniMax-H3-Fun-Controlnet-Union) by alibaba-pai (PAI) - **Fun ControlNet Union for MiniMax-H3** — single unified control adapter covering canny, depth, HED, MLSD, and pose conditioning for H3 video generation. `MiniMax-H3-Fun-Controlnet-Union.safetensors` (6.81 GB); Apache-2.0 with MiniMax H3 Community License terms for the base model.

* **MiniMax-H3 Concept Embeddings** ([Comfy-Org/MiniMax-H3 · `embeddings/`](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/embeddings)) - 10 small trigger/textual-inversion **concept embeddings** (0.5–1.5 MB each) invoked by keyword in a prompt: `art_is_explosion`, `blooming_flowers`, `bullet_time`, `dark_magic`, `fire_breath`, `four_seasons`, `kiss_camera`, `spiral_ascent`, `storm_magic`, `truman_show`. MiniMax H3 Community License applies to the base model.

* [ComfyUI-H3-ResCascade](https://github.com/tazmannner/ComfyUI-H3-ResCascade) by tazmannner - Hires-finish pack for MiniMax-H3: render at 1 MP, then refine to 1080p/1440p through [LBH-123-AI's latent upscaler](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler) — keeps the 1 MP take, the pass-1 audio and the fine detail. Also ships hold transfer, face-tile re-stitching, front-loaded sigmas and a resolution switch. Needs the upscaler weights in `models/latent_upscale_models`; the full anime chain also wants the same author's Fast De-rope / FaceDetail / AnimeCadence packs. MIT.*﻿
<p id="guides" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ Guides & Tutorials

### ▣ Official Guides

* [Video Prompt Writing Guide (Base)](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) - Official MiniMax-H3 prompt writing guide for base (FL2VA) mode: prompt structure, camera language, scene composition, best practices for text-to-video and image-to-video.*
* [Video Prompt Writing Guide (Reference)](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md) - Official guide for reference (Ref2VA) mode: multi-modal reference inputs, image/video/audio reference handling, prompt construction for omni-reference generation.*

### ▣ ComfyUI Tutorials

* [ComfyUI MiniMax-H3 Tutorial](https://docs.comfy.org/tutorials/video/minimax/minimax-h3) - Official ComfyUI documentation tutorial for MiniMax-H3 setup and usage.*
* [ComfyUI MiniMax-H3 Guide (nimblecloud13)](https://github.com/nimblecloud13/ComfyUI-MiniMax-H3-Guide) - Plain-English beginner guide to MiniMax-H3 in ComfyUI, delivered as a **PDF plus a self-contained HTML page** (download the HTML — GitHub renders it as source). Every entry answers what it is, what it does to the image or video, and what to set it to, across seven sections: big picture, what the model does, the parts, file names, settings, your hardware, first run. Sizing advice is written for a **16 GB card with 32 GB RAM**, with notes for smaller cards.*
* [MiniMax H3 Day-0 Support in ComfyUI](https://blog.comfy.org/p/minimax-h3-day-0-support-in-comfyui) - ComfyUI blog post covering open weights, native audio, 2K video output, and local execution on a 3060.*

### ▣ Performance

* [MiniMax H3 — Performance & Best-Configuration Report](guides/minimax-h3-performance.md) - Local-inference performance guide for MiniMax H3 (FL2VA / Ref2VA) across consumer & workstation GPUs, Apple Silicon, and the DGX Spark — distilled from 2 hard-numbered benchmarks and 17 community field reports. Covers a TL;DR config recommendation, hardware tiers, the best speed/quality recipe, and caveats & licensing.*
* [MiniMax H3 on an RTX 3060 12GB: what we actually measured](https://www.minimaxh3tutorial.com/rtx-3060) - Real-world write-up of running MiniMax-H3 on a 12 GB RTX 3060 — what actually fits, at what resolution and step counts, and the configuration that worked.*
* [MiniMax H3 speed-up notes (matsuo-koya)](https://github.com/matsuo-koya/minimax-h3-notes) - Three weeks of field notes from one RTX 5090 (WSL2, ComfyUI 0.33) building a home lip-sync music-video studio: INT8 ConvRot, Turbo 8-step, comfy-kitchen INT8 attention, a self-converted FastH3 4-step ComfyUI LoRA, a pull-based 5090+4090 segment queue, the 345-frame stall cliff on the 4090, and negative results (Zironic H3MemoryOptimization silently changes output; ToneCompensate unneeded; PDD Acc-LoRAs need a missing sampler). Two conversion findings: diffusers→ComfyUI H3 LoRAs have **swapped fused `fc1` halves**, and ComfyUI silently falls back to tiled VAE decode on OOM. Full Japanese write-up + English summary. MIT.
* [MiniMax H3 on an 8 GB Laptop — Six Measured Traps](https://github.com/FlowForgeLabAi/-h3-8gb-traps) by [FlowForgeLabAi](https://github.com/FlowForgeLabAi) - Field notes from an RTX 5060 Laptop 8 GB (sm_120) + 16 GB RAM, each trap with a reproduction. Two that change how you configure: the wall is **16 GB of system RAM, not 8 GB of VRAM** — the tell is `nvidia-smi` power drawn flat at 34–36 W against 64–98 W healthy; and the SageAttention patch bypasses `optimized_attention`, so backend flags have no effect while it is installed. Also: `SaveVideo`'s H.264 path fails with EINVAL on odd width or height (use `VHS_VideoCombine`); a turbo LoRA on a pruned base applies **208 of 259 modules**; and `--disable-pinned-memory` is required below 16 GB. Three-tier companion pack (20 / 8 / 4 steps): [MiniMax-H3-8GB-Workflows](https://github.com/FlowForgeLabAi/MiniMax-H3-8GB-Workflows). Both repos MIT.
* [MiniMax-H3 on 8 GB VRAM — Resolution Benchmark](https://github.com/0937BOY/minimax-h3-8gb-benchmark) by 0937BOY - Ref2VA resolution presets and VRAM findings on an 8 GB RTX 3050, with a [23-node workflow](https://raw.githubusercontent.com/0937BOY/minimax-h3-8gb-benchmark/main/workflow/minimax_h3_ref2v_8gb.json). ⚠️ Non-commercial licence; needs [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes).
* [Local AI video GPU benchmark (roangws)](https://github.com/roangws/local-ai-video-gpu-benchmark) - H3 alongside LTX-2.5, Wan 2.2 and HunyuanVideo: per-clip minutes, VRAM, RAM and cost on five workstation GPUs.

### ▣ Prompting & Prompt Datasets

* [MiniMax H3 — 1,000-Prompt Curation](https://github.com/yangzhou-chaofan/minimax-h3-1000-prompts) - Curated index + analysis of the `ostris/minimax_h3_1k` dataset (1,000 prompts + 768p clips, generated with the pruned INT8-ConvRot FL2VA checkpoint). Explains H3's 3-field prompt structure (`integrated_multimodal_description` / `overall_soundscape` / `non_diegetic_music`), highlights 10 reusable prompts with commentary, and compares H3 vs Seedance / Veo / Kling.*
* [Interactive atlas of all 1,000 clips (neta.art)](https://neta.art/use-cases/en/h3-1000-prompt-list) - Browse every clip from the 1K prompt dataset — every prompt, every style — with per-clip metadata: shooting-style/subject filters, prompt / soundscape / music / aspect-ratio / dialogue details, one-click generate or download.*
* [Codex × MiniMax H3 自动成片与验收 Skill](https://github.com/JiaYang-BUAA/codex-minimax-h3-video-skill) - Codex Skill for automated multi-shot H3 video production + QA: Codex splits storyboards and writes prompts, Z-Image generates first/last frames, **MiniMax H3 Director** schedules H3 shot generation (with audio), HyperFrames handles editable timeline editing/rendering, then Codex verifies dialogue (ASR), continuity, black frames, and specs — with local rework loops. Windows 11 + PowerShell 7 + ComfyUI ≥ 0.30. MIT; no model weights bundled.


<p id="wf" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ Workflow & Technical Notes

<a id="wf-comfyui"></a>

ComfyUI workflow templates and community graphs for MiniMax-H3, organized by generation mode. Direct-import `.json` links where available; pack repos link to the repo root.

| Workflow | Author | Mode | Description |
| :--- | :---: | :---: | :--- |
| [Text-to-Video (T2V)](https://github.com/Comfy-Org/workflow_templates/blob/main/archived/api_hailuo_minimax_t2v.json) | Comfy-Org | T2VA | Official Comfy-Org template — now API-based (Hailuo/Minimax API); archived. |
| [OrbitQuant T2VA Workflow](https://huggingface.co/WaveCut/MiniMax-H3-OrbitQuant-W4A4/resolve/main/comfyui/workflows/MiniMax-H3-OrbitQuant-T2VA.json) | WaveCut | T2VA | Ready-to-import ComfyUI workflow for OrbitQuant W4A4; derived from Comfy-Org T2V. |
| [OrbitQuant T2VA API Workflow](https://huggingface.co/WaveCut/MiniMax-H3-OrbitQuant-W4A4/resolve/main/comfyui/workflows/MiniMax-H3-OrbitQuant-T2VA-api.json) | WaveCut | T2VA | API-prompt version of the OrbitQuant T2VA workflow. |
| [T2V — Custom Prompt](https://github.com/Hearmeman24/comfyui-minimax/blob/master/workflows/MiniMax%20H3/MiniMax%20-%20T2V%20-%20Custom%20Prompt.json) | Hearmeman24 | T2VA | You write the full H3 prompt; Turbo LoRA + preview wired. |
| [T2V — Auto Prompt](https://github.com/Hearmeman24/comfyui-minimax/blob/master/workflows/MiniMax%20H3/MiniMax%20-%20T2V%20-%20Auto%20Prompt.json) | Hearmeman24 | T2VA | VLM writes the full six-section H3 prompt from one line. |
| [Base Prompt generator](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/Minimax%20H3%20Base%20Prompt%20generator.json) | StefanFalkok | T2VA | Writes the full six-section H3 prompt from a short idea; pairs with the I2V/Ref2V graphs. |
| [Turbo v4 8-step T2VA](https://huggingface.co/BennyDaBall/MiniMax-H3-Workflows/resolve/main/MiniMax_H3_Turbo_v4_8step_T2VA_BennyDaBall.json) | BennyDaBall | T2VA | Text-to-video+audio with the Turbo v4 LoRA at 1.0; core nodes only. |
| [Live Wallpaper Prompt generator](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/Minimax%20H3%20Live%20Wallpaper%20Prompt%20generator%20%28Copy%29.json) | StefanFalkok | T2VA | Writes looping live-wallpaper prompts. |
| [Image-to-Video (I2V)](https://github.com/Comfy-Org/workflow_templates/blob/main/archived/api_hailuo_minimax_i2v.json) | Comfy-Org | I2VA | Official Comfy-Org template — API-based; archived. |
| [I2V — Custom Prompt](https://github.com/Hearmeman24/comfyui-minimax/blob/master/workflows/MiniMax%20H3/MiniMax%20-%20I2V%20-%20Custom%20Prompt.json) | Hearmeman24 | I2VA | You write the prompt; image input + Turbo LoRA + preview. |
| [I2V — Auto Prompt](https://github.com/Hearmeman24/comfyui-minimax/blob/master/workflows/MiniMax%20H3/MiniMax%20-%20I2V%20-%20Auto%20Prompt.json) | Hearmeman24 | I2VA | VLM writes the H3 prompt from one line + image. |
| [INT8 I2V (javano2610.2.1)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_int8_I2V-javano2610.2.1.json) | javawock7618 | I2VA | INT8 low-VRAM image-to-video workflow — FLF/I2V with Extend, ControlNet Union V2V, Latent Upscaler, and LightVAE. Current build. |
| [I2V](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/Minimax%20H3%20I2V.json) | StefanFalkok | I2VA | Image-to-video graph with stock LoRA/standard nodes. |
| [Open-H3 Face Region — prompt to 2K](https://huggingface.co/BennyDaBall/MiniMax-H3-Workflows/resolve/main/OpenH3_FaceRegion_Prompt_to_2K_BennyDaBall.json) | BennyDaBall | I2VA | Draft at 768p, then a 2560×1440 regenerate that keeps faces and lip sync. ⚠️ Needs Face Region, Open-H3-Regenerate and LBH latent upscaler nodes. |
| [RIFE VFI Interpolation](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/RIFE%20VFI%20Interpolation.json) | StefanFalkok | Utility | Frame-interpolation post-pass. |
| [FL2V GGUF Workflow](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/minimax_fl2v_gguf_workflow.json) | Abiray | FL2VA | ComfyUI workflow for loading/running the GGUF-quantized FL2VA model. |
| [Multi-Reference Fight (wushu)](https://huggingface.co/Jojocodex/wushu-action-v7-minimax-h3-fl2va-ref2va-lora/resolve/main/Minimax%20h3%E5%A4%9A%E5%8F%82%E8%80%83%E5%8F%8C%E9%87%87%E6%89%93%E6%96%97%E5%B7%A5%E4%BD%9C%E6%B5%81.json) | Jojocodex | FL2VA | Multi-reference dual-dispatch combat graph for the wushu LoRAs — several references per fight beat. |
| [Video (generic API)](https://github.com/Comfy-Org/workflow_templates/blob/main/archived/api_hailuo_minimax_video.json) | Comfy-Org | Ref2VA | Official Comfy-Org generic API video template; archived. |
| [OrbitQuant Ref2VA API Workflow](https://huggingface.co/WaveCut/MiniMax-H3-OrbitQuant-W4A4/resolve/main/comfyui/workflows/MiniMax-H3-OrbitQuant-Ref2VA-api.json) | WaveCut | Ref2VA | API-prompt version of the OrbitQuant Ref2VA workflow. |
| [Ref2VA GGUF Workflow](https://huggingface.co/Abiray/MiniMax-H3-GGUF/resolve/main/minimax_ref2va_gguf_workflow.json) | Abiray | Ref2VA | ComfyUI workflow for the GGUF-quantized Ref2VA model. |
| [R2V — Auto Prompting + Reference Manager](https://github.com/Hearmeman24/ComfyUI-MiniMaxRefPack/blob/main/example_workflows/MiniMax%20R2V%20-%20Auto%20Prompting%20%2B%20Reference%20Manager.json) | Hearmeman24 | Ref2VA | All 18 references wired once; H3 prompt auto-written; preview out (RefPack node). |
| [R2V — Auto Prompt](https://github.com/Hearmeman24/comfyui-minimax/blob/master/workflows/MiniMax%20H3/MiniMax%20-%20R2V%20-%20Auto%20Prompt.json) | Hearmeman24 | Ref2VA | VLM writes the H3 prompt from references. |
| [R2V (video_minimax_h3_r2v)](https://github.com/Hearmeman24/comfyui-minimax/blob/master/workflows/MiniMax%20H3/video_minimax_h3_r2v.json) | Hearmeman24 | Ref2VA | Reference-to-video workflow (stock naming). |
| [Deno R2V Turbo 8+2](https://huggingface.co/Deno2026/MiniMax-H3-DenoMix/resolve/main/workflows/Deno_MiniMax_H3_R2V_Turbo_8plus2.json) | Deno2026 | Ref2VA | DenoMix low-res Turbo 8-step pass, ×2 latent upscale, 2-step refine (896×512 → 1792×1024). ⚠️ Needs DENO Custom Nodes, LBH H3 Latent Upscaler, KJNodes and VideoHelperSuite. (GPL-3.0-only) |
| [Deno R2V 16GB Tiled Sampler](https://huggingface.co/Deno2026/MiniMax-H3-DenoMix/resolve/main/workflows/Deno_MiniMax_H3_R2V_16GB_Tiled_Sampler.json) | Deno2026 | Ref2VA | Low-VRAM tiled-sampler R2V graph for DenoMix. (GPL-3.0-only) |
| [INT8 R2V (javano2612.1)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_int8_R2V-javano2612.1.json) ┊ [jvX 2612.2](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_R2V-jvX-javano2612.2.json) | javawock7618 | Ref2VA | INT8 reference-to-video with Extend, ControlNet Union V2V, Latent Upscaler and Veda Sparse Attention. |
| [Ref2V](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/Minimax%20H3%20Ref2V.json) | StefanFalkok | Ref2VA | Reference-to-video graph with stock nodes. |
| [Ref2V Prompt generator](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/Minimax%20H3%20Ref2V%20Prompt%20generator.json) | StefanFalkok | Ref2VA | Writes the H3 prompt for reference-to-video from references. |
| [Face Refiner V2V](https://huggingface.co/StefanFalkok/Minimax_H3_Workflows/resolve/main/Minimax%20H3/Face%20Refiner%20V2V.json) | StefanFalkok | Ref2VA | Face refinement for an existing clip. |
| [Music-Video — Long-Shot Latent-Mask (Base+Ref)](https://huggingface.co/RuneXX/Minimax-H3-Workflows/resolve/main/Music-Video/Minimax-H3_-_Music-Video_Long-Shot-Latent-Mask_Base-Ref.json) | RuneXX | Ref2VA | Music-video workflow: long single shot with latent masking, base + reference conditioning. |
| [Music-Video — Long-Shot Latent-Mask (Multi-Scene Ref)](https://huggingface.co/RuneXX/Minimax-H3-Workflows/resolve/main/Music-Video/Minimax-H3_-_Music-Video_Long-Shot-Latent-Mask_MultiScene-Ref.json) | RuneXX | Ref2VA | Music-video workflow: multi-scene reference conditioning with latent masking. |
| [V2V — Extend Any Video (latent masking)](https://huggingface.co/RuneXX/Minimax-H3-Workflows/resolve/main/Video-to-Video/Minimax-H3_-_V2V_Extend_Any_Video_latent_masking.json) | RuneXX | Ref2VA | Video-to-video extension of any source clip via latent masking. |
| [H3 Seamless Chain (CORE)](https://huggingface.co/joeygambino/MiniMax-H3-Multishot-Workflow/resolve/main/workflows/H3_Seamless_Chain_CORE.json) | joeygambino | Multi-shot | Core seamless multi-shot chaining graph (FL2VA/Ref2VA clips). |
| [H3 Seamless Chain v2](https://huggingface.co/joeygambino/MiniMax-H3-Multishot-Workflow/resolve/main/workflows/H3_Seamless_Chain_v2.json) | joeygambino | Multi-shot | Multi-shot chaining workflow (v2). |
| [H3 Extend Take](https://huggingface.co/joeygambino/MiniMax-H3-Multishot-Workflow/resolve/main/workflows/H3_Extend_Take.json) | joeygambino | Multi-shot | Clip extension / take workflow. |
| [H3 Keyframes](https://huggingface.co/joeygambino/MiniMax-H3-Multishot-Workflow/resolve/main/workflows/H3_Keyframes.json) | joeygambino | Multi-shot | Keyframe-conditioned chaining. |
| [Music-Video — Multi-Scene Shot-by-Shot](https://huggingface.co/RuneXX/Minimax-H3-Workflows/resolve/main/Music-Video/Minimax-H3_-_Music-Video_Multi-Scene_Shot-by-Shot.json) | RuneXX | Multi-shot | Music-video workflow that builds a multi-scene clip shot-by-shot. |
| [comfy-MiniMax-H3-workflows (pack)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows) | javawock7618 | Bundle | Full INT8 low-VRAM acceleration stack: INT8 + native Block Sparse Attention + Spectrum + Lightx2v + Turbo + native Extend + Fun ControlNet Union V2V (openpose/canny/depth) + Latent Upscaler + TTS (+ Music, Ref2Image, LLM system-prompt utilities). |
| [PlagueKind-MinimaxH3 (pack)](https://huggingface.co/Plaguekind/Minimax-H3) | Plaguekind | Bundle | "Ease of use" I2V/R2V workflow line, currently **V9** (needs his nodepack v1.4.7 + latest ComfyUI), with an included fast turbo LoRA; Eros / Sulphur-model and FaceID compatible. Older V1–V8 kept under `old/`. MIT. |
| [INT8 TTS (javano2612.1)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_int8_TTS-javano2612.1.json) | javawock7618 | Bundle | Audio-only speech generation. |
| [Music3](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/extra/MiniMax-Music3-javano2608.1.json) | javawock7618 | Bundle | Music generation workflow. |
| [Ref2Image](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/extra/MiniMax_int8-Ref2Image-javano2608.2.json) | javawock7618 | Bundle | Reference-to-image utility. |
| [INT8 Bridge (javano2612.1)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_int8_Bridge-javano2612.1.json) ┊ [H3-Bridge 2611.1](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_ComfyUI-H3-Bridge-javano2611.1.json) | javawock7618 | Bundle | Transition clip between two videos; dedicated node-pack variant included. |
| [INT8 FR (javano2611.3)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_int8_FR-javano2611.3.json) | javawock7618 | Bundle | Face refinement for generated video. |
| [FL2VA LLM system prompt](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/llm_system_prompt_for_minimax-h3_fl2va-2608.6.txt) | javawock7618 | Bundle | Drop-in LLM system prompt for auto-writing structured FL2VA prompts (pair with a local LLM node). |
| [Ref2VA LLM system prompt](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/llm_system_prompt_for_minimax-h3_ref2va-2611.2.txt) | javawock7618 | Bundle | Ref2VA counterpart of the FL2VA LLM system prompt. |
| [Context Chain (javano2612.2)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_ComfyUI-H3-Context-Chain-jvX-javano2612.2.json) | javawock7618 | Ref2VA | Long-form reference-to-video in one chunk with context-window nodes; needs H3-Context-Chain + jvXnodes. |
| [H3 Edit (javano2612.1)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_ComfyUI-H3-Edit-javano2612.1.json) | javawock7618 | Utility | All-in-one video editing with filmstrip trimming, masking and built-in vfx adapter; needs ComfyUI-H3-Edit. |
| [H3 Refiner (javano2612.1)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/MiniMax_ComfyUI-H3-Refiner-javano2612.1.json) | javawock7618 | Utility | Face and hand refinement with region and target selection; needs H3-Refiner + jvXnodes. |
| [Context Chain LLM prompt (2612.3)](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/resolve/main/llm_system_prompt_for_minimax-h3_context-chain-2612.3.txt) | javawock7618 | Bundle | LLM system prompt for long-form context-chain structured prompts. |
| [MiniMax-H3-Multishot-Workflow (pack)](https://huggingface.co/joeygambino/MiniMax-H3-Multishot-Workflow) | joeygambino | Bundle | ComfyUI-H3-Multishot node pack + multi-shot workflows + presenter demo. Apache-2.0. |
| [Six upscale routes (pack)](https://huggingface.co/AI-KSK/minimax-h3-video-upscale-six-routes-294) | AI-KSK | Bundle | Six upscale/redraw graphs: one LTX 2.5 V2V and five H3 two-/three-stage routes. |
| [VoxCPM digital human (pack)](https://huggingface.co/AI-KSK/minimax-h3-voxcpm-digital-human-289) | AI-KSK | Bundle | Single-character and two-character dialogue graphs driven by VoxCPM speech. |
| [Keyframe timeline (pack)](https://huggingface.co/AI-KSK/minimax-h3-keyframe-timeline-two-graphs-300) | AI-KSK | Bundle | FL2VA first/last-frame and Ref2VA multi-reference graphs with keyframe story beats. |
| [H25 hybrid multi-ref (pack)](https://huggingface.co/AI-KSK/minimax-h3-h25-hybrid-multiref-293) | AI-KSK | Bundle | H25 hybrid multi-reference 8-step graph. |
| [H3 Ad Recast (pack)](https://github.com/m24927605/h3-long-ads) | m24927605 | Bundle | Recasts an ad's person and product in one pass with synced dialogue; also a 30 s product-ad graph. ⚠️ Needs ComfyUI master (context windows). MIT. |
| [MiniMax-H3-ComfyUI workflows (pack)](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/tree/main/workflows) | Alissonerdx | Bundle | 22 graphs for the repo's LMS, LMS repair, style transfer, VFX edit, head swap, character swap, face motion and motion-transfer LoRAs, plus planner and image-swap variants. |
| [SOLRICKS upscaler workflows (pack)](https://huggingface.co/SOLRICKS/MiniMax-H3-Upscaler/tree/main/SOLRICKS_MiniMaxH3_Workflows_T2V_I2V_FLF_Ref2V_V3_AllWorkflows) | SOLRICKS | Bundle | Five T2V / I2V / FLF / Ref2V / V2V graphs for the upscaler node. |
| [H3 side-by-side chain](https://github.com/LucianoCirino/h3-side-by-side-chain) | LucianoCirino | Multi-shot | Character swaps by side-by-side latent pinning, chained with Geiru Context; two workflow JSONs. |
| [Motion LoRAs workflows (pack)](https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs) | kentskooking | Bundle | Five graphs for Anim2D Motion V1 and AnimateDiff V2, including an 8-image loop, audio-reactive and auto-prompt variants. |
| [Temporal Upscaler workflows (pack)](https://huggingface.co/BobMcoy/Minimax-H3-Temporal-Latent-Upscaler/tree/main/workflows) | BobMcoy | Bundle | Six graphs for the temporal de-smear + spatial upscale stack: minimal example, unified production, ultra quality, OpenRegenerate-IC and Ultra V2 / V2.1. |

*Comfy-Org's original `templates/video_minimax_h3_*` T2V/I2V/R2V graphs were moved to `archived/` and are now API-based (Hailuo/Minimax API) templates — links above point to the archived JSONs.*

*StefanFalkok's repo was restructured again: the `Minimax H3 Face Refine/` subfolder is gone and the `I2V — Face Refine` graph was removed upstream. `Minimax H3/` now holds seven graphs, including `Face Refiner V2V.json`, the live-wallpaper prompt generator and a RIFE interpolation pass. For PDD-Acc 8-step acceleration, use the [alibaba-pai Acc LoRAs](https://huggingface.co/alibaba-pai/MiniMax-H3-Acc-LoRAs) directly (see [Turbo](#checkpoints)).*

*javawock7618 renames the workflow JSONs frequently — if a pinned link above 404s, browse the [repo tree](https://huggingface.co/javawock7618/comfy-MiniMax-H3-workflows/tree/main) for the current build.*

*AI-KSK packs are source exports with SHA256 manifests — no inference was run and no weights are bundled; verify workflow, node, model and cover rights separately.*

<!-- MARKDOWN LINKS & IMAGES -->
[telegram-shield]: https://img.shields.io/badge/TokenDiff-26A5E4?style=for-the-badge&logo=telegram&logoColor=white
[telegram-url]: https://t.me/TokenDiff
[x-shield]: https://img.shields.io/badge/wildmindai-000000?style=for-the-badge&logo=x&logoColor=white
[x-url]: https://x.com/wildmindai

[gh-Comfy--Org]: https://img.shields.io/badge/Comfy--Org-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Abiray]: https://img.shields.io/badge/Abiray-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DiffSynth-Studio]: https://img.shields.io/badge/DiffSynth--Studio-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DmitryDB]: https://img.shields.io/badge/DmitryDB-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-WaveCut]: https://img.shields.io/badge/WaveCut-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-dummy9996]: https://img.shields.io/badge/dummy9996-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ethanfel]: https://img.shields.io/badge/ethanfel-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rockerBOO]: https://img.shields.io/badge/rockerBOO-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Kijai]: https://img.shields.io/badge/Kijai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-AX1Y2JP]: https://img.shields.io/badge/AX1Y2JP-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-tsolful]: https://img.shields.io/badge/tsolful-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-realrebelai]: https://img.shields.io/badge/realrebelai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rzgar]: https://img.shields.io/badge/rzgar-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-larryvrh]: https://img.shields.io/badge/larryvrh-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-drbaph]: https://img.shields.io/badge/drbaph-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-vantagewithai]: https://img.shields.io/badge/vantagewithai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Mamad8]: https://img.shields.io/badge/Mamad8-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-NicoLab28]: https://img.shields.io/badge/NicoLab28-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-lightx2v]: https://img.shields.io/badge/lightx2v-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ModelsLab]: https://img.shields.io/badge/ModelsLab-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Wuli--art]: https://img.shields.io/badge/Wuli--art-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-zjwfufu]: https://img.shields.io/badge/zjwfufu-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Deno2026]: https://img.shields.io/badge/Deno2026-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Coffmeteor]: https://img.shields.io/badge/Coffmeteor-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-fkyyy]: https://img.shields.io/badge/fkyyy-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-dully3865]: https://img.shields.io/badge/dully3865-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LBH-123-AI]: https://img.shields.io/badge/LBH--123--AI-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-sandpies]: https://img.shields.io/badge/sandpies-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-nimblecloud13]: https://img.shields.io/badge/nimblecloud13-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-ModelTC]: https://img.shields.io/badge/ModelTC-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-pytraveler]: https://img.shields.io/badge/pytraveler-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-lihaoyun6]: https://img.shields.io/badge/lihaoyun6-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LBH-123-AI]: https://img.shields.io/badge/LBH--123--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Asirus]: https://img.shields.io/badge/Asirus-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-tutututututu]: https://img.shields.io/badge/tutututututu-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-t8star]: https://img.shields.io/badge/t8star-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-abakanai]: https://img.shields.io/badge/abakanai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Winnougan]: https://img.shields.io/badge/Winnougan-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-unsloth]: https://img.shields.io/badge/unsloth-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-MarxistLeninist]: https://img.shields.io/badge/MarxistLeninist-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-joyfox]: https://img.shields.io/badge/joyfox-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ethanfel]: https://img.shields.io/badge/ethanfel-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-antirez]: https://img.shields.io/badge/antirez-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-smhfacct]: https://img.shields.io/badge/smhfacct-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-infosave]: https://img.shields.io/badge/infosave-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DIE2025]: https://img.shields.io/badge/DIE2025-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-vizart-vj]: https://img.shields.io/badge/vizart--vj-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-scottmudge]: https://img.shields.io/badge/scottmudge-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-starsFriday]: https://img.shields.io/badge/starsFriday-lightgrey?style=flat-square&logo=github&logoColor=white
[gh-Hearmeman]: https://img.shields.io/badge/Hearmeman-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-joeygambino]: https://img.shields.io/badge/joeygambino-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-hoidhxd]: https://img.shields.io/badge/hoidhxd-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-FastVideo]: https://img.shields.io/badge/FastVideo-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-drozbay]: https://img.shields.io/badge/drozbay-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-sonnybox]: https://img.shields.io/badge/sonnybox-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-xmarre]: https://img.shields.io/badge/xmarre-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-SexGod1979]: https://img.shields.io/badge/SexGod1979-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-alibaba-pai]: https://img.shields.io/badge/alibaba--pai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Beidouqixing]: https://img.shields.io/badge/Beidouqixing-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-adehong]: https://img.shields.io/badge/adehong-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-NTU-yiwen]: https://img.shields.io/badge/NTU--yiwen-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Hippotes]: https://img.shields.io/badge/Hippotes-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-barelymining]: https://img.shields.io/badge/barelymining-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-pottokao]: https://img.shields.io/badge/pottokao-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LoboForge]: https://img.shields.io/badge/LoboForge-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rootonchair]: https://img.shields.io/badge/rootonchair-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-TenStrip]: https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-WarmBloodAban]: https://img.shields.io/badge/WarmBloodAban-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-silveroxides]: https://img.shields.io/badge/silveroxides-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-xtanqn]: https://img.shields.io/badge/xtanqn-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ssjenforcer191]: https://img.shields.io/badge/ssjenforcer191-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Playtime--AI]: https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-KennethFal]: https://img.shields.io/badge/KennethFal-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-prithivMLmods]: https://img.shields.io/badge/prithivMLmods-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-fal]: https://img.shields.io/badge/fal-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-orangesouth]: https://img.shields.io/badge/orangesouth-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Inner--Reflections]: https://img.shields.io/badge/Inner--Reflections-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-suryatmodulus]: https://img.shields.io/badge/suryatmodulus-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-vpakarinen]: https://img.shields.io/badge/vpakarinen-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Jojocodex]: https://img.shields.io/badge/Jojocodex-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-JOKER141]: https://img.shields.io/badge/JOKER141-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-MATLOWAI]: https://img.shields.io/badge/MATLOWAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-matlod]: https://img.shields.io/badge/matlod-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-shamanic]: https://img.shields.io/badge/shamanic-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DANNY621]: https://img.shields.io/badge/DANNY621-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-bghira]: https://img.shields.io/badge/bghira-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-EllaPriest45]: https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-nikdevs]: https://img.shields.io/badge/nikdevs-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-mvp--lab]: https://img.shields.io/badge/mvp--lab-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-HardGravy2]: https://img.shields.io/badge/HardGravy2-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Alissonerdx]: https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-coolthor]: https://img.shields.io/badge/coolthor-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Rkss]: https://img.shields.io/badge/Rkss-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-taxexempt]: https://img.shields.io/badge/taxexempt-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-UntMods]: https://img.shields.io/badge/UntMods-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-videorebirth]: https://img.shields.io/badge/videorebirth-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-neph1]: https://img.shields.io/badge/neph1-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LiseTY]: https://img.shields.io/badge/LiseTY-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ostris]: https://img.shields.io/badge/ostris-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-akatz--ai]: https://img.shields.io/badge/akatz--ai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Veda--Sparse]: https://img.shields.io/badge/Veda--Sparse-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-SOLRICKS]: https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-isichan--ai]: https://img.shields.io/badge/isichan--ai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-RunningHubAI]: https://img.shields.io/badge/RunningHubAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Cseti]: https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Felldude]: https://img.shields.io/badge/Felldude-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rehan--fal]: https://img.shields.io/badge/rehan--fal-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Gonzaluigi]: https://img.shields.io/badge/Gonzaluigi-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ij]: https://img.shields.io/badge/ij-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-akhaliq]: https://img.shields.io/badge/akhaliq-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ZhengmingYu]: https://img.shields.io/badge/ZhengmingYu-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-maxsssssss]: https://img.shields.io/badge/maxsssssss-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Alex995647]: https://img.shields.io/badge/Alex995647-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-intel-ai]: https://img.shields.io/badge/intel--ai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-witcherderivia]: https://img.shields.io/badge/witcherderivia-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Justlora]: https://img.shields.io/badge/Justlora-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-aptech0081]: https://img.shields.io/badge/aptech0081-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-NyckM]: https://img.shields.io/badge/NyckM-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ms13d]: https://img.shields.io/badge/ms13d-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-taobao--content--ai]: https://img.shields.io/badge/taobao--content--ai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-OliviaRossi]: https://img.shields.io/badge/OliviaRossi-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-FX--FeiHou]: https://img.shields.io/badge/FX--FeiHou-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LiconStudio]: https://img.shields.io/badge/LiconStudio-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-0001hmnt]: https://img.shields.io/badge/0001hmnt-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-lynaNSFW]: https://img.shields.io/badge/lynaNSFW-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Zakyrie]: https://img.shields.io/badge/Zakyrie-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LastEpisode]: https://img.shields.io/badge/LastEpisode-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-AbrahamPJ]: https://img.shields.io/badge/AbrahamPJ-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-S3ckn11g0r]: https://img.shields.io/badge/S3ckn11g0r-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-jialidddh]: https://img.shields.io/badge/jialidddh-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Spectrallic]: https://img.shields.io/badge/Spectrallic-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-yeowon]: https://img.shields.io/badge/yeowon-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-funnygeeker]: https://img.shields.io/badge/funnygeeker-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-neonforestmist]: https://img.shields.io/badge/neonforestmist-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-tazmannner]: https://img.shields.io/badge/tazmannner-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-johndpope]: https://img.shields.io/badge/johndpope-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-VoidEclipseAI]: https://img.shields.io/badge/VoidEclipseAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-kentskooking]: https://img.shields.io/badge/kentskooking-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Agnes--AI]: https://img.shields.io/badge/Agnes--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-HelioAI]: https://img.shields.io/badge/HelioAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-BobMcoy]: https://img.shields.io/badge/BobMcoy-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-QuantFunc]: https://img.shields.io/badge/QuantFunc-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DataifyResearch]: https://img.shields.io/badge/DataifyResearch-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-WAS]: https://img.shields.io/badge/WAS-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-SweetSmile]: https://img.shields.io/badge/SweetSmile-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-MelloModels]: https://img.shields.io/badge/MelloModels-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-nexurlabs]: https://img.shields.io/badge/nexurlabs-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-inlineresearch]: https://img.shields.io/badge/inlineresearch-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-indhic--ai]: https://img.shields.io/badge/indhic--ai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-PotatoForge]: https://img.shields.io/badge/PotatoForge-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[badge-civitai]: https://img.shields.io/badge/CivitAI-1976D2?style=flat-square

[ltype-character]: https://img.shields.io/badge/Character-0077cc?style=flat-square
[ltype-style]: https://img.shields.io/badge/Style-6f42c1?style=flat-square
[ltype-motion]: https://img.shields.io/badge/Motion-17a2b8?style=flat-square
[ltype-physics]: https://img.shields.io/badge/Physics-e83e8c?style=flat-square
[ltype-camera]: https://img.shields.io/badge/Camera-fe7d37?style=flat-square
[ltype-utility]: https://img.shields.io/badge/Utility-28a745?style=flat-square
[ltype-research]: https://img.shields.io/badge/Research-6c757d?style=flat-square
[ltype-nsfw]: https://img.shields.io/badge/NSFW-b02a37?style=flat-square
[ltype-audio]: https://img.shields.io/badge/Audio-20c997?style=flat-square

[badge-bf16]: https://img.shields.io/badge/bf16-0077cc?style=flat-square
[badge-fp16]: https://img.shields.io/badge/fp16-0077cc?style=flat-square
[badge-fp8]: https://img.shields.io/badge/fp8-28a745?style=flat-square
[badge-mxfp8]: https://img.shields.io/badge/mxfp8-20c997?style=flat-square
[badge-fp32]: https://img.shields.io/badge/fp32-6c757d?style=flat-square
[badge-int8]: https://img.shields.io/badge/int8-17a2b8?style=flat-square
[badge-int4]: https://img.shields.io/badge/int4-ffc107?style=flat-square
[badge-oQ4e]: https://img.shields.io/badge/oQ4e-ffc107?style=flat-square
[badge-w4a8]: https://img.shields.io/badge/w4a8-fe7d37?style=flat-square
[badge-w6a8]: https://img.shields.io/badge/w6a8-d9534f?style=flat-square
[badge-nvfp4]: https://img.shields.io/badge/nvfp4-6f42c1?style=flat-square
[badge-Q2_K]: https://img.shields.io/badge/Q2__K-e05d44?style=flat-square
[badge-Q3_K_M]: https://img.shields.io/badge/Q3__K__M-fe7d37?style=flat-square
[badge-Q3_K_S]: https://img.shields.io/badge/Q3__K__S-fe7d37?style=flat-square
[badge-Q4_0]: https://img.shields.io/badge/Q4__0-dfb317?style=flat-square
[badge-Q4_1]: https://img.shields.io/badge/Q4__1-dfb317?style=flat-square
[badge-Q4_K_M]: https://img.shields.io/badge/Q4__K__M-dfb317?style=flat-square
[badge-Q4_K_S]: https://img.shields.io/badge/Q4__K__S-dfb317?style=flat-square
[badge-Q5_0]: https://img.shields.io/badge/Q5__0-97c00f?style=flat-square
[badge-Q5_1]: https://img.shields.io/badge/Q5__1-97c00f?style=flat-square
[badge-Q5_K_M]: https://img.shields.io/badge/Q5__K__M-97c00f?style=flat-square
[badge-Q5_K_S]: https://img.shields.io/badge/Q5__K__S-97c00f?style=flat-square
[badge-Q6_K]: https://img.shields.io/badge/Q6__K-0077cc?style=flat-square
[badge-Q8_0]: https://img.shields.io/badge/Q8__0-28a745?style=flat-square
[badge-UD-Q2_K_XL]: https://img.shields.io/badge/UD-Q2__K__XL-e05d44?style=flat-square
[badge-UD-Q3_K_XL]: https://img.shields.io/badge/UD-Q3__K__XL-fe7d37?style=flat-square
[badge-IQ1_S]: https://img.shields.io/badge/IQ1__S-b02a37?style=flat-square
[badge-IQ1_M]: https://img.shields.io/badge/IQ1__M-d64545?style=flat-square
[badge-noinfo]: https://img.shields.io/badge/no%20description-6c757d?style=flat-square&logoColor=white

[cat-cond]: https://img.shields.io/badge/Conditioning-0077cc?style=flat-square
[cat-prompt]: https://img.shields.io/badge/Prompt-28a745?style=flat-square
[cat-upscale]: https://img.shields.io/badge/Upscaling-fe7d37?style=flat-square
[cat-accel]: https://img.shields.io/badge/Acceleration-6f42c1?style=flat-square
[cat-port]: https://img.shields.io/badge/Port-17a2b8?style=flat-square
[cat-face]: https://img.shields.io/badge/Face%20Refine-e83e8c?style=flat-square
