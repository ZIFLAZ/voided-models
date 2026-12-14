# 3D

Text or image to 3D model (.glb). Text is drawn as a clean picture first, then turned into 3D.

**Best per tier:** max: TRELLIS.2 4B text or image to 3D (experimental, may not fit 8 GB VRAM)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| max | TRELLIS.2 4B text or image to 3D (experimental, may not fit 8 GB VRAM) | 16.24 GB | 16 GB | 32 GB | n/a (tool model, nothing to refuse) | `3d-trellis2` | [microsoft/TRELLIS.2-4B](https://huggingface.co/microsoft/TRELLIS.2-4B/tree/main) (whole repo) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
