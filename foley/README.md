# Sound for videos

Makes sound that matches a video and adds it in. Not for commercial use; not in the friend ZIP.

**Best per tier:** normal: MMAudio large v2 (sound for videos)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| normal | MMAudio large v2 (sound for videos) | 10.73 GB | 5 GB | 10 GB | no filter (sound model) | `foley-mmaudio` | [mmaudio_large_44k_v2.pth](https://huggingface.co/hkchengrex/MMAudio/resolve/main/weights/mmaudio_large_44k_v2.pth)<br>[synchformer_state_dict.pth](https://huggingface.co/hkchengrex/MMAudio/resolve/main/ext_weights/synchformer_state_dict.pth)<br>[v1-44.pth](https://huggingface.co/hkchengrex/MMAudio/resolve/main/ext_weights/v1-44.pth)<br>[open_clip_pytorch_model.bin](https://huggingface.co/apple/DFN5B-CLIP-ViT-H-14-384/resolve/main/open_clip_pytorch_model.bin)<br>[config.json](https://huggingface.co/nvidia/bigvgan_v2_44khz_128band_512x/resolve/main/config.json)<br>[bigvgan_generator.pt](https://huggingface.co/nvidia/bigvgan_v2_44khz_128band_512x/resolve/main/bigvgan_generator.pt) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
