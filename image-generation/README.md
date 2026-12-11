# Image generation

Text to image.

**Best per tier:** low: Z-Image Turbo + Heretic encoder, normal: FLUX 3 Image Klein + Heretic encoder (makes + edits images)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| low | Z-Image Turbo + Heretic encoder | 6.5 GB | 6 GB | 12 GB | uncensored (Heretic text encoder) | `image-zimage-turbo` | [z-image-turbo-Q4_K_M.gguf](https://huggingface.co/unsloth/Z-Image-Turbo-GGUF/resolve/main/z-image-turbo-Q4_K_M.gguf)<br>[DreamFast/qwen3-4b-heretic](https://huggingface.co/DreamFast/qwen3-4b-heretic/tree/main) (files matching `*Q4_K_M*.gguf`)<br>[ae.safetensors](https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/resolve/main/split_files/vae/ae.safetensors) |
| normal | FLUX 3 Image Klein + Heretic encoder (makes + edits images) | 7.5 GB | 8 GB | 16 GB | uncensored (Heretic text encoder) | `image-flux3-klein` | [flux-3-image-klein-Q4_K_M.gguf](https://huggingface.co/unsloth/flux-3-image-klein-GGUF/resolve/main/flux-3-image-klein-Q4_K_M.gguf)<br>[flux3-klein-te-heretic-dhq-Q4_K_M.gguf](https://huggingface.co/pottokao/FLUX.3-Klein-Text-Encoder-Heretic-DHQ-GGUF/resolve/main/flux3-klein-te-heretic-dhq-Q4_K_M.gguf)<br>[mmproj-flux3-klein-te-heretic-dhq-f16.gguf](https://huggingface.co/pottokao/FLUX.3-Klein-Text-Encoder-Heretic-DHQ-GGUF/resolve/main/mmproj-flux3-klein-te-heretic-dhq-f16.gguf)<br>[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/tree/main) (files matching `**/*vae*.safetensors`) |
| normal | Chroma1-HD (fully unfiltered base) | 9.3 GB | 8 GB | 16 GB | unfiltered base (trained without NSFW filter) | `image-chroma1-hd` | [Chroma1-HD-Q4_K_M.gguf](https://huggingface.co/silveroxides/Chroma1-HD-GGUF/resolve/main/Chroma1-HD-Q4_K_M.gguf)<br>[city96/t5-v1_1-xxl-encoder-gguf](https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main) (files matching `*Q5_K_M*.gguf`)<br>[ae.safetensors](https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/resolve/main/split_files/vae/ae.safetensors) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
