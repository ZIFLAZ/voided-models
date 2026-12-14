# Video

Text or image to video. Image-only video models get a first frame drawn from your text automatically.

**Best per tier:** normal: Wan 2.2 TI2V 5B (text or image to video), high: Wan 2.2 14B text or image to video (text is drawn as a picture first; slow, 10+ min/clip), max: Wan 2.2 14B text-to-video (very slow)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| normal | Wan 2.2 TI2V 5B (text or image to video) | 12.9 GB | 8 GB | 16 GB | no refusals (open base; limited NSFW training) | `video-wan22-5b` | [Wan2.2-TI2V-5B-Q8_0.gguf](https://huggingface.co/QuantStack/Wan2.2-TI2V-5B-GGUF/resolve/main/Wan2.2-TI2V-5B-Q8_0.gguf)<br>[city96/umt5-xxl-encoder-gguf](https://huggingface.co/city96/umt5-xxl-encoder-gguf/tree/main) (files matching `*Q8_0*.gguf`)<br>[wan2.2_vae.safetensors](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/vae/wan2.2_vae.safetensors) |
| high | Wan 2.2 14B text or image to video (text is drawn as a picture first; slow, 10+ min/clip) | 25.5 GB | 8 GB | 32 GB | no refusals (open base; limited NSFW training) | `video-wan22-i2v-14b` | [QuantStack/Wan2.2-I2V-A14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/tree/main) (files matching `LowNoise/*Q4_K_M*.gguf`)<br>[QuantStack/Wan2.2-I2V-A14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/tree/main) (files matching `HighNoise/*Q4_K_M*.gguf`)<br>[city96/umt5-xxl-encoder-gguf](https://huggingface.co/city96/umt5-xxl-encoder-gguf/tree/main) (files matching `*Q8_0*.gguf`)<br>[wan_2.1_vae.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/vae/wan_2.1_vae.safetensors) |
| max | Wan 2.2 14B text-to-video (very slow) | 25.5 GB | 8 GB | 32 GB | no refusals (open base; limited NSFW training) | `video-wan22-t2v-14b` | [QuantStack/Wan2.2-T2V-A14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-T2V-A14B-GGUF/tree/main) (files matching `LowNoise/*Q4_K_M*.gguf`)<br>[QuantStack/Wan2.2-T2V-A14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-T2V-A14B-GGUF/tree/main) (files matching `HighNoise/*Q4_K_M*.gguf`)<br>[city96/umt5-xxl-encoder-gguf](https://huggingface.co/city96/umt5-xxl-encoder-gguf/tree/main) (files matching `*Q8_0*.gguf`)<br>[wan_2.1_vae.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/vae/wan_2.1_vae.safetensors) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
