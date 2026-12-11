# Text / chat

Uncensored chat models. All run in Voided's chat; the ones marked vision can also look at images.

**Best per tier:** low: Qwen3.5 9B abliterated (Huihui), normal: Gemma 4 12B abliterated (Huihui), high: Qwen3.8 27B abliterated (Huihui) - slow, offloads to RAM, max: Gemma 4 31B Heretic - needs 32 GB+ RAM

| Tier | Model | Disk | VRAM | RAM | Uncensored | Import folder name | Download |
|---|---|---|---|---|---|---|---|
| low | Qwen3.5 9B abliterated (Huihui) | 6.25 GB | 7 GB | 8 GB | uncensored (abliterated) | `chat-qwen35-9b` | [Huihui-Qwen3.5-9B-abliterated.Q4_K_M.gguf](https://huggingface.co/mradermacher/Huihui-Qwen3.5-9B-abliterated-GGUF/resolve/main/Huihui-Qwen3.5-9B-abliterated.Q4_K_M.gguf)<br>[Huihui-Qwen3.5-9B-abliterated.mmproj-Q8_0.gguf](https://huggingface.co/mradermacher/Huihui-Qwen3.5-9B-abliterated-GGUF/resolve/main/Huihui-Qwen3.5-9B-abliterated.mmproj-Q8_0.gguf) |
| normal | Gemma 4 12B abliterated (Huihui) | 7.56 GB | 8 GB | 12 GB | uncensored (abliterated) | `chat-gemma4-12b` | [Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-Q4_K.gguf](https://huggingface.co/huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-GGUF/resolve/main/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-Q4_K.gguf)<br>[mmproj-model-bf16.gguf](https://huggingface.co/huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-GGUF/resolve/main/mmproj-model-bf16.gguf) |
| high | Qwen3.8 27B abliterated (Huihui) - slow, offloads to RAM | 17.7 GB | 8 GB | 24 GB | uncensored (abliterated) | `chat-qwen38-27b` | [huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF/tree/main) (files matching `*Q4_K*.gguf`)<br>[huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF/tree/main) (files matching `*mmproj*.gguf`) |
| max | Gemma 4 31B Heretic - needs 32 GB+ RAM | 17.5 GB | 8 GB | 32 GB | uncensored (Heretic) | `chat-gemma4-31b` | [Stabhappy/gemma-4-31B-it-heretic-Gguf](https://huggingface.co/Stabhappy/gemma-4-31B-it-heretic-Gguf/tree/main) (files matching `*Q4_K_M*.gguf`) |
| max | Qwen4 35B-A3B abliterated (Huihui) - needs 48 GB+ RAM | 36.93 GB | 8 GB | 48 GB | uncensored (abliterated) | `chat-qwen4-35b-a3b` | [Huihui-Qwen4-35B-A3B-abliterated.i1-Q4_K_M.gguf](https://huggingface.co/mradermacher/Huihui-Qwen4-35B-A3B-abliterated-i1-GGUF/resolve/main/Huihui-Qwen4-35B-A3B-abliterated.i1-Q4_K_M.gguf) |

VRAM = GPU memory for good speed. RAM = system memory needed. Models bigger than your VRAM still run, slower, by using RAM.

## Download by hand and import

1. Download every file listed for the model (click the links; for a "whole repo" entry use the **Files** tab, or run `hf download <repo> --local-dir <folder>`).
2. Put them in a folder named exactly like the **Import folder name** column (for example `chat-gemma4-12b`). Keep sub-folders as they are in the repo.
3. In Voided open **models > import from folder / USB** and pick that folder (or the folder that holds several of them).

Voided checks the files and installs the model. Single `.gguf` chat models also work loose: just import the folder they are in.
Easier: in Voided, click **install** next to the model, or ask the chat "download the newest uncensored model".

[Back to all models](../README.md)
