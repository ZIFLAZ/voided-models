# Depth estimation

Depth maps from photos.

**Best per tier:** low: Depth Anything V2 Small, normal: Depth Anything V2 Base

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| low | Depth Anything V2 Small | 0.1 GB | 1 GB | 4 GB | n/a (tool model, nothing to refuse) | `depth-da2-small` | [depth-anything/Depth-Anything-V2-Small-hf](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf/tree/main) (whole repo) |
| normal | Depth Anything V2 Base | 0.4 GB | 2 GB | 6 GB | n/a (tool model, nothing to refuse) | `depth-da2-base` | [depth-anything/Depth-Anything-V2-Base-hf](https://huggingface.co/depth-anything/Depth-Anything-V2-Base-hf/tree/main) (whole repo) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
