# `Voided`

Run AI models locally on a Windows PC. Use the optional Android app to chat and generate pictures from your phone.

**[Download for Windows x64](https://github.com/ZIFLAZ/voided/releases/latest/download/Voided-Windows-x64.zip)** · **[Download the Android APK](https://github.com/ZIFLAZ/voided/releases/latest/download/Voided-Remote.apk)** · [Release notes and checksums](https://github.com/ZIFLAZ/voided/releases/latest)

### Install Voided Remote on Android 8+

[![Scan with your camera to download Voided Remote for Android](Voided-Remote-download.png)](https://github.com/ZIFLAZ/voided/releases/latest/download/Voided-Remote.apk)

Scan with your **phone camera** to download the latest APK. You can also tap the image. Existing users of the original app need to install this update once. Future versions check GitHub on launch and ask before installing.

### Connect to your PC

1. Extract the Windows ZIP and follow `READ ME FIRST.txt`. The setup offers CPU and NVIDIA options. Download models separately in the app.
2. Open **Settings → Phone & background**. The first QR downloads the app. Enable **Allow phone access**, then select **Show pairing QR**. Scan this second code inside **Voided Remote**. Keep the pairing code private.
3. Use the same trusted Wi-Fi, or connect both devices to Tailscale and select it on the PC before pairing. To finish jobs after closing the window, enable **Keep running when closed** and leave the PC awake.

Use **Chats**, **Jobs** and **Settings** on your phone to switch conversations, track requests and choose a model and strength. You can dictate a draft or attach files. Desktop chat and job sharing and phone Agent access each have their own switch on the PC.

## Model catalog

The shared model list for **Voided**, the offline, uncensored AI app by [@ZIFLAZ on TikTok](https://www.tiktok.com/@ziflaz).
Every copy of Voided reads `models.json` from this repo, so new models show up for everyone.

## Categories

- [Text / chat](text/README.md) (5 models)
- [Code](code/README.md) (2 models)
- [Vision (image understanding)](vision/README.md) (3 models)
- [Embeddings](embeddings/README.md) (1 models)
- [Image generation](image-generation/README.md) (3 models)
- [Image editing](image-editing/README.md) (1 models)
- [Video](video/README.md) (3 models)
- [Speech to text](speech-to-text/README.md) (2 models)
- [Text to speech](text-to-speech/README.md) (2 models)
- [Music / audio](music/README.md) (1 models)
- [Sound for videos](foley/README.md) (1 models)
- [Segmentation](segmentation/README.md) (2 models)
- [Background removal](background-removal/README.md) (1 models)
- [Depth estimation](depth/README.md) (2 models)
- [Object detection](object-detection/README.md) (1 models)
- [Upscaling](upscaling/README.md) (1 models)
- [3D](3d/README.md) (1 models)

## Tiers

Each tier includes everything in the tiers below it. **Normal** is what Voided comes with.

### Low: +15.4 GB (total about 16 GB)

Light set. Fast, smaller models. Needs up to 7 GB VRAM and 12 GB RAM to run every model well.

| Category | Model | Disk | VRAM | RAM | Uncensored |
|---|---|---|---|---|---|
| Chat + vision | Qwen3.5 9B abliterated (Huihui) | 6.25 GB | 7 GB | 8 GB | uncensored (abliterated) |
| Embeddings (document search) | EmbeddingGemma 2 | 0.6 GB | CPU | 2 GB | n/a (tool model, nothing to refuse) |
| Image generation + editing | Z-Image Turbo + Heretic encoder | 6.5 GB | 6 GB | 12 GB | uncensored (Heretic text encoder) |
| Speech to text | Whisper large-v3 turbo (q5, small) | 0.57 GB | 2 GB | 4 GB | n/a (tool model, nothing to refuse) |
| Text to speech | Kokoro 82M (fast voices) | 0.36 GB | 1 GB | 4 GB | n/a (tool model, nothing to refuse) |
| Image segmentation | SAM 2.1 large | 0.9 GB | 3 GB | 8 GB | n/a (tool model, nothing to refuse) |
| Depth estimation | Depth Anything V2 Small | 0.1 GB | 1 GB | 4 GB | n/a (tool model, nothing to refuse) |
| Object detection | YOLO26 medium | 0.05 GB | 1 GB | 4 GB | n/a (tool model, nothing to refuse) |
| Image upscaling | Real-ESRGAN x4 | 0.07 GB | 2 GB | 6 GB | n/a (tool model, nothing to refuse) |

### Normal: +69.1 GB (total about 85 GB)

Recommended for 8 GB VRAM + 16 GB RAM (preinstalled). Needs up to 8 GB VRAM and 16 GB RAM to run every model well.

| Category | Model | Disk | VRAM | RAM | Uncensored |
|---|---|---|---|---|---|
| Chat + vision | Gemma 4 12B abliterated (Huihui) | 7.56 GB | 8 GB | 12 GB | uncensored (abliterated) |
| Chat + vision (code) | Qwen2.5 Coder 7B abliterated (coding) | 4.68 GB | 7 GB | 8 GB | uncensored (abliterated) |
| Image generation + editing | FLUX 3 Image Klein + Heretic encoder (makes + edits images) | 7.5 GB | 8 GB | 16 GB | uncensored (Heretic text encoder) |
| Image generation + editing | Chroma1-HD (fully unfiltered base) | 9.3 GB | 8 GB | 16 GB | unfiltered base (trained without NSFW filter) |
| Text or image to video | Wan 2.2 TI2V 5B (text or image to video) | 12.9 GB | 8 GB | 16 GB | no refusals (open base; limited NSFW training) |
| Speech to text | Whisper large-v3 turbo (full) | 1.62 GB | 3 GB | 6 GB | n/a (tool model, nothing to refuse) |
| Text to speech | Qwen3-TTS 1.7B (voice cloning) | 4.5 GB | 6 GB | 12 GB | n/a (tool model, nothing to refuse) |
| Music / audio generation | ACE-Step 1.5 (songs with lyrics) | 9.0 GB | 6 GB | 16 GB | n/a (tool model, nothing to refuse) |
| Sound for videos | MMAudio large v2 (sound for videos) | 10.73 GB | 5 GB | 10 GB | no filter (sound model) |
| Background removal | BiRefNet background removal | 0.9 GB | 3 GB | 8 GB | n/a (tool model, nothing to refuse) |
| Depth estimation | Depth Anything V2 Base | 0.4 GB | 2 GB | 6 GB | n/a (tool model, nothing to refuse) |

### High: +55.7 GB (total about 141 GB)

Bigger models. Run slower with CPU offload. Needs up to 8 GB VRAM and 32 GB RAM to run every model well.

| Category | Model | Disk | VRAM | RAM | Uncensored |
|---|---|---|---|---|---|
| Chat + vision | Qwen3.8 27B abliterated (Huihui) - slow, offloads to RAM | 17.7 GB | 8 GB | 24 GB | uncensored (abliterated) |
| Chat + vision (code) | Qwen2.5 Coder 14B abliterated (coding, offloads) | 8.99 GB | 8 GB | 16 GB | uncensored (abliterated) |
| Text or image to video | Wan 2.2 14B text or image to video (text is drawn as a picture first; slow, 10+ min/clip) | 25.5 GB | 8 GB | 32 GB | no refusals (open base; limited NSFW training) |
| Image segmentation | SAM 3 (segment by text, needs free HF access form + token) | 3.5 GB | 4 GB | 8 GB | n/a (tool model, nothing to refuse) |

### Max: +96.2 GB (total about 237 GB)

Everything, including models far too big for this PC to run well. Download only if you really want them. Needs up to 16 GB VRAM and 48 GB RAM to run every model well.

| Category | Model | Disk | VRAM | RAM | Uncensored |
|---|---|---|---|---|---|
| Chat + vision | Qwen4 35B-A3B abliterated (Huihui) - needs 48 GB+ RAM | 36.93 GB | 8 GB | 48 GB | uncensored (abliterated) |
| Chat + vision | Gemma 4 31B Heretic - needs 32 GB+ RAM | 17.5 GB | 8 GB | 32 GB | uncensored (Heretic) |
| Text or image to video | Wan 2.2 14B text-to-video (very slow) | 25.5 GB | 8 GB | 32 GB | no refusals (open base; limited NSFW training) |
| Text or image to 3D | TRELLIS.2 4B text or image to 3D (experimental, may not fit 8 GB VRAM) | 16.24 GB | 16 GB | 32 GB | n/a (tool model, nothing to refuse) |

## What "uncensored" means here

- **uncensored (abliterated / Heretic):** the model's refusal behaviour was removed, so it answers anything.
- **Heretic text encoder:** the image model's prompt reader was uncensored, so prompts are not weakened.
- **unfiltered base:** trained without an NSFW filter.
- **no refusals:** open video models with no safety layer, but little NSFW in their training data.
- **n/a:** tool models (speech, depth, detection...) that have nothing to refuse.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

## Adding a model

Add an entry to `models.json` (same fields as the others: `id`, `name`, `category`, `tier`, `sizeGB`, `vramGB`, `ramGB`, `uncensored`, `backend`, `files`, `folder`), then run `python build_catalog_repo.py models.json .` from the Voided source to rebuild the folders.
