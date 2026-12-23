### Hi, I'm uep 👋

Founder & builder in Tokyo working on bilingual local LLMs, targeted abliteration, and fast on-device inference across Apple Silicon and NVIDIA Blackwell.

#### Featured Release — Muse Glimmer 1.5 30B (JA / EN / ZH Abliterated)
All 6 formats & verified evaluations: **[Hugging Face Collection](https://huggingface.co/collections/uep1up/muse-glimmer-15-ja-en-abliterated)**

| Format | Target | Highlights |
|---|---|---|
| [**GGUF**](https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-GGUF) | Mac / Windows / Linux (`llama.cpp`) | `IQ2_M`–`Q8_0`, `QAT-Q4_K`, `Dyn-Q3/Q5_K_XL` + DFlash-2 + Vision (`mmproj-Q8_0`), up to **297 tok/s** (RTX 5090) |
| [**ExecuTorch**](https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch) | Apple Silicon Metal & Blackwell CUDA | `metal-int4` (~**90 tok/s** M5 Max) & `cuda-int4-sm120` / `cuda-nvfp4` (up to **407 tok/s** Blackwell) |
| [**NVFP4**](https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-NVFP4) | NVIDIA Blackwell (`sm_120`) | Standalone ModelOpt FP4 weights for vLLM / TensorRT-LLM / SGLang |
| [**MLX 4-bit**](https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-MLX-4bit) / [**3-bit**](https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-MLX-3bit) | Apple Silicon (32GB / 24GB) | `mlx-vlm` with DFlash-2 (~3.6×) |
| [**BF16 Base**](https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated) | Re-quantization / Fine-tuning | Harmless KL `0.056`, **0/40** refusals across EN / JA / ZH (Chat & Think) |

#### Links
- 🤗 Hugging Face: [huggingface.co/uep1up](https://huggingface.co/uep1up)
- 𝕏 Twitter / X: [@uep1up](https://x.com/uep1up)
