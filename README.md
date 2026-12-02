# Local 1.5B Direct-Answer LLM

Fine-tuned `Qwen/Qwen2.5-1.5B` using Unsloth QLoRA on a free Colab T4 GPU, then quantized to `Q4_K_M` GGUF so it runs locally on a 4 GB VRAM GPU (GTX 1650) via Ollama.

## Why

Wanted a lightweight local model that gives short, straight-to-the-point answers without unnecessary filler.

## Files

- `train_my_2b_llm.ipynb` — Colab notebook that builds the filtered dataset (`yahma/alpaca-cleaned` trimmed to concise responses + direct-style examples), fine-tunes with QLoRA, and exports to `Q4_K_M` GGUF.
- `Modelfile` — Ollama config using the same `### User:` / `### Assistant:` prompt template the model was trained on.

## Running Locally with Ollama

1. Place your exported `Qwen2.5-1.5B.Q4_K_M.gguf` file in this directory (excluded from git due to GitHub's 100 MB file limit).
2. Build and run the model:

```bash
ollama create mymodel -f Modelfile
ollama run mymodel
```
