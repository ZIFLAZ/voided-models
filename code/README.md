# Code

Uncensored coding models. Voided's chat model can hand coding jobs to these as helper agents.

**Best per tier:** normal: Qwen2.5 Coder 7B abliterated (coding), high: Qwen2.5 Coder 14B abliterated (coding, offloads)

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| normal | Qwen2.5 Coder 7B abliterated (coding) | 4.68 GB | 7 GB | 8 GB | uncensored (abliterated) | `code-qwen25-coder-7b` | [bartowski/Qwen2.5-Coder-7B-Instruct-abliterated-GGUF](https://huggingface.co/bartowski/Qwen2.5-Coder-7B-Instruct-abliterated-GGUF/tree/main) (files matching `*Q4_K_M.gguf`) |
| high | Qwen2.5 Coder 14B abliterated (coding, offloads) | 8.99 GB | 8 GB | 16 GB | uncensored (abliterated) | `code-qwen25-coder-14b` | [bartowski/Qwen2.5-Coder-14B-Instruct-abliterated-GGUF](https://huggingface.co/bartowski/Qwen2.5-Coder-14B-Instruct-abliterated-GGUF/tree/main) (files matching `*Q4_K_M.gguf`) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
