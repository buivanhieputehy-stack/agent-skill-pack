# Real-ESRGAN — Method Notes (upscaling step for our AI video pipeline)

## Vetting header
- **Repo:** https://github.com/xinntao/Real-ESRGAN (owner: Xintao Wang, Tencent ARC Lab / SIAT CAS — author of the ICCVW 2021 Real-ESRGAN paper; also maintains BasicSR, GFPGAN, facexlib)
- **Created:** 2021-07-19 · **Last code push:** 2024-08-06 (repo metadata still updated 2026-12-01; mature/stable, low recent code churn) · **Commits:** 138 · **Releases:** 10
- **Stars:** 37,820 · **Forks:** 4,576 · **Watchers:** 259 · **License:** BSD-3-Clause · **Language:** Python/PyTorch
- **Verdict: SAFE to learn from / standard tool.** One of the most widely used open-source super-resolution projects; integrated into countless downstream tools (Upscayl, Waifu2x-Extension-GUI, VapourSynth vs-realesrgan, etc.). Text-level review only — nothing was installed or executed in this pass. Dependencies are mainstream (basicsr, facexlib, gfpgan, torch, opencv, Pillow). Known behaviours to be aware of (not red flags): the video script auto-downloads model weights from the project's own GitHub Releases on first run, shells out to ffmpeg for frame extraction/encoding, and will pip-install `ffmpeg-python` if missing — all documented, all pointing at official sources. No credential prompts, no obfuscation, no exfiltration patterns in the reviewed text.
- **Status:** METHOD LEARNED ONLY. Not installed. Any install/run needs the user's separate approval (PyTorch stack is heavy — see resource notes).

## What it does
Blind real-world super-resolution / restoration: takes degraded low-res images or video frames and reconstructs a higher-res, cleaner version. Trained on purely synthetic degradations, so it handles blur, noise, JPEG artifacts — exactly the softness/compression look our AI-generated clips have.

## Model variants (pick per content type)
| Model | Arch / size | Scale | Use for |
|---|---|---|---|
| `RealESRGAN_x4plus` | RRDBNet, 23 blocks (large) | x4 native | General photos / realistic footage — the default quality choice |
| `RealESRNet_x4plus` | RRDBNet, 23 blocks | x4 | Same as above but trained with MSE only — smoother, less "invented" texture, fewer artifacts |
| `RealESRGAN_x2plus` | RRDBNet, 23 blocks | x2 native | When only a 2x bump is needed (e.g. 1080p → 4K) without a resize-down step |
| `RealESRGAN_x4plus_anime_6B` | RRDBNet, 6 blocks (small) | x4 | Anime **images** / illustrations |
| `realesr-animevideov3` | SRVGGNetCompact, 16 conv (XS) | x4 (also usable x1–x3) | Anime **video** — small and fast, the right pick for animated/stick-figure content |
| `realesr-general-x4v3` | SRVGGNetCompact, 32 conv (S) | x4 | General scenes, small/fast; supports adjustable denoise strength |

Weights are `.pth` files hosted on the repo's GitHub Releases (downloaded into a `weights/` folder).

## Key parameters
- `--outscale / -s` — final output scale, arbitrary (e.g. 2, 3.5). The net runs at its native scale, then a LANCZOS4 resize adjusts to the requested outscale. Practical use: run x4 model with `-s 2` for a clean 2x result with restoration benefits.
- `-t / --tile` — tile size for tiled inference (0 = no tiling). Smaller tiles = less VRAM, slower, and can introduce block seams. The main lever when hitting CUDA OOM (the code itself suggests lowering tile on OOM). `--tile_pad` (default overlap padding, 10) and `--pre_pad` mitigate seams/borders.
- `--face_enhance` — pipes faces through GFPGAN (separate model, GFPGANv1.3/v1.4) for face restoration while Real-ESRGAN handles the background. Not supported with anime models (auto-disabled). Only worth it for realistic human faces.
- `--denoise_strength / -dn` — only for `realesr-general-x4v3`: blends the general model with its "wdn" (with-denoise) twin; <1 = stronger denoising but risk of over-smoothing, 1 = default.
- `--fp32` — full precision; default is fp16 (half), which is faster and halves VRAM. Use fp32 only if fp16 artifacts appear.
- Video script extras: `--fps` (override output fps; defaults to source fps), `--num_process_per_gpu` (parallel workers — IO-bound, so multiprocessing helps), `--extract_frame_first` (fallback if streaming ffmpeg errors), `--suffix`, `--ffmpeg_bin`.
- NCNN portable binary flags differ slightly: `-s` accepts only 2/3/4, `-t` tile size (0=auto), `-n` model name, `-g` GPU id, `-j` thread counts, `-x` TTA mode; it does **not** support arbitrary outscale or face enhance.

## Video workflow (frame-by-frame — no temporal model)
Real-ESRGAN has **no temporal consistency**: every frame is upscaled independently. Flicker/shimmer on fine detail is a known trade-off, worst with the big x4plus model, least with the small animevideov3.

Two routes:

**Route A — PyTorch video script (streaming, preferred if installed)**
1. `inference_realesrgan_video.py` probes the input with ffprobe (resolution, fps, frame count, audio presence).
2. Frames stream in via ffmpeg pipe (raw BGR), each frame is enhanced, and enhanced frames stream straight into an ffmpeg writer (libx264, yuv420p) at the original fps, with the original audio track copied through (`acodec copy`).
3. Multi-GPU / multi-process: the video is split into time segments, processed in parallel, then merged.
4. `--extract_frame_first` switches to the disk-based variant below if streaming fails.

**Route B — extract → upscale → re-encode (works with the NCNN portable binary too)**
1. Extract frames losslessly: ffmpeg → PNG sequence (`-qscale:v 1 -qmin 1 -qmax 1 -vsync 0`, `frame%08d.png`).
2. Upscale the whole frame folder with the chosen model (PyTorch image script or NCNN binary), output as jpg/png frames.
3. Note the source fps first; re-encode frames at exactly that fps with libx264 / yuv420p.
4. Mux the original audio back in (`-map 0:v:0 -map 1:a:0 -c:a copy`).

For our pipeline this slots in as the **last step after editing/captions are final** (upscale the finished render, not the raw generations — fewer frames wasted if we re-edit, and burned-in subtitles upscale along with everything else; note captions will be "restored" too, which can slightly alter text edges — test on a short clip first).

## Invocation sketch (for later, only if approved)
- Images: `inference_realesrgan.py -n <model> -i <in> -o <out> -s <outscale> [-t <tile>] [--face_enhance]`
- Video: `inference_realesrgan_video.py -i <clip.mp4> -n <model> -s 2 --suffix outx2` (optionally `CUDA_VISIBLE_DEVICES=...` and `--num_process_per_gpu 2`)
- Zero-PyTorch alternative: the official `realesrgan-ncnn-vulkan` portable binary (Vulkan — runs on Intel/AMD/NVIDIA, no CUDA needed) with `-i/-o/-n/-s/-t` flags per Route B.

## Resource requirements — honest assessment
- **Install footprint:** PyTorch + torchvision + basicsr/facexlib/gfpgan stack ≈ several GB of disk (CUDA wheels are the bulk). The NCNN portable binary is the light alternative (self-contained, includes models).
- **VRAM:** fp16 x4plus on 1080p frames without tiling wants roughly 4–8 GB; tiling (`-t 256`/`512`) brings it down to ~2–4 GB at a speed cost. The small models (animevideov3, general-x4v3) are far lighter (~1–2 GB, tileable to less).
- **CPU-only:** technically possible, practically painful — expect seconds-to-minutes **per frame** with x4plus; a 3-minute 24 fps clip is 4,320 frames. Not viable for video on CPU except with the tiny models and short clips.
- **Our VM reality:** this machine is a small shared VM (~1.5 shared vCPU, ~6 GB RAM, **no GPU**). Running Real-ESRGAN here for video is **not realistic** — even the disk/RAM footprint of the PyTorch stack is a squeeze, and CPU frame times would turn a 2–3 minute clip into a many-hours job with flicker risk.
- **Recommended route if the user approves later:** run it on a **cloud GPU** (the repo's own Colab demos exist for images and anime video; Replicate also hosts a demo) or any rented GPU instance — upload finished clip → upscale with animevideov3 (animated content) or general-x4v3/x4plus (realistic) at `-s 2` → download. On a modest cloud GPU, animevideov3 processes video at multiple fps, so a short clip is a minutes-scale, low-cost job. Keep the local VM for orchestration only.
- **Model choice for our content:** stick-figure/animated samples → `realesr-animevideov3`; realistic AI scenes → `realesr-general-x4v3` (fast) or `RealESRGAN_x4plus` (best quality, slowest); faces prominent → add `--face_enhance` (non-anime only).

## Caveats
- Frame-independent processing → temporal flicker; always QC a few seconds before committing to a full render.
- x4-native models with `-s 2` still do the full x4 compute then downscale — cost is the x4 cost.
- NCNN route can show slight block inconsistency vs the PyTorch result (it tiles internally).
- Repo code is from 2021–2024 era (torch>=1.7, Python>=3.7); on a modern stack expect some dependency pinning friction if installed locally — another reason to prefer the NCNN binary or a hosted GPU demo.
