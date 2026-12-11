# Segmentation

Cut out objects.

**Best per tier:** low: SAM 2.1 large, high: SAM 3 (segment by text, needs free HF access form + token)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| low | SAM 2.1 large | 0.9 GB | 3 GB | 8 GB | n/a (tool model, nothing to refuse) | `segment-sam21` | [facebook/sam2.1-hiera-large](https://huggingface.co/facebook/sam2.1-hiera-large/tree/main) (whole repo) |
| high | SAM 3 (segment by text, needs free HF access form + token) | 3.5 GB | 4 GB | 8 GB | n/a (tool model, nothing to refuse) | `segment-sam3` | [facebook/sam3](https://huggingface.co/facebook/sam3/tree/main) (whole repo) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
