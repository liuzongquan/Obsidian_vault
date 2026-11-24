---
title: "Poros: Streaming LoRA fine-tuning of Qwen2.5-72B on a 16 GB Mac or 24 GB RTX 4090"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-11-25T02:18:41+08:00"
link: "https://discuss.huggingface.co/t/poros-streaming-lora-fine-tuning-of-qwen2-5-72b-on-a-16-gb-mac-or-24-gb-rtx-4090/192490"
tags: ["Poros", "流式LoRA", "Qwen2.5-72B"]
---

# Poros: Streaming LoRA fine-tuning of Qwen2.5-72B on a 16 GB Mac or 24 GB RTX 4090

Poros实现分块流式LoRA微调，可在24GB 4090或16GB Mac上微调Qwen2.5-72B并给出显存与步时数据。

[阅读原文](https://discuss.huggingface.co/t/poros-streaming-lora-fine-tuning-of-qwen2-5-72b-on-a-16-gb-mac-or-24-gb-rtx-4090/192490)

## 内容

I built Poros to fine-tune models larger than VRAM or unified memory. Frozen 4-bit weights stream block-by-block from RAM or SSD while the GPU holds one block and the adapters; backward reloads and recomputes in reverse. On dense models you get an ordinary PEFT LoRA adapter to load the usual way.

| Machine | Model | Peak memory | Step time |
| --- | --- | --- | --- |
| RTX 4090 24 GB | Qwen2.5-72B | 13.5 GiB VRAM | 17.7 s/step |
| M4 Mac 16 GB | Qwen2.5-72B | 11.4 GiB | 41.1 s/step |
| RTX 4060 Laptop 8 GB | Qwen3-30B-A3B | 6.0 GiB VRAM | 13.6 s/step |

On the Hub: [Caistro-Labs/qwen2.5-72b-akkadian-en-lora](https://huggingface.co/Caistro-Labs/qwen2.5-72b-akkadian-en-lora), a rank-32 `Qwen/Qwen2.5-72B` PEFT LoRA for Akkadian-to-English translation, trained on 24 GB cards, one at a time (BLEU 1.64 base to 50.08 on 2,870 held-out test lines, same greedy decoding).

Supports dense/MoE Qwen, Gemma, OLMoE, and DeepSeek-V2 (SFT, DPO, ORPO, SimPO, KTO, IPO). Trade-offs: limited to LoRA adapters and one GPU (Linux with NVIDIA or Apple Silicon), and slower than on-GPU training when a model already fits.

```
pip install poros-train
poros machine
```

2 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/poros-streaming-lora-fine-tuning-of-qwen2-5-72b-on-a-16-gb-mac-or-24-gb-rtx-4090/192490)
