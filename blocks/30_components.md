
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

