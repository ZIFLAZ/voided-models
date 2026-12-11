# Text to speech

Reading replies out loud and voice cloning.

**Best per tier:** low: Kokoro 82M (fast voices), normal: Qwen3-TTS 1.7B (voice cloning)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| low | Kokoro 82M (fast voices) | 0.36 GB | 1 GB | 4 GB | n/a (tool model, nothing to refuse) | `tts-kokoro` | [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M/tree/main) (files matching `{config.json,kokoro-v1_0.pth,voices/*.pt}`) |
| normal | Qwen3-TTS 1.7B (voice cloning) | 4.5 GB | 6 GB | 12 GB | n/a (tool model, nothing to refuse) | `tts-qwen3-clone` | [Qwen/Qwen3-TTS-12Hz-1.7B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base/tree/main) (whole repo) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
