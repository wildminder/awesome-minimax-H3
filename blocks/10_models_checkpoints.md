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
