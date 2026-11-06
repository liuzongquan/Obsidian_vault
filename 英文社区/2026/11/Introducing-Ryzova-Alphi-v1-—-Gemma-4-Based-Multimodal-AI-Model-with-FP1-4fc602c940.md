---
title: "Introducing Ryzova Alphi v1 — Gemma 4-Based Multimodal AI Model with FP16 & GGUF"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-06T01:07:17+08:00"
link: "https://discuss.huggingface.co/t/introducing-ryzova-alphi-v1-gemma-4-based-multimodal-ai-model-with-fp16-gguf/191474"
tags: ["Ryzova Alphi", "Gemma 4", "GGUF"]
---

# Introducing Ryzova Alphi v1 — Gemma 4-Based Multimodal AI Model with FP16 & GGUF

Ryzova发布基于Gemma 4 E2B-it的多模态模型Alphi v1，提供FP16与多种GGUF量化，尚无完整基准。

[阅读原文](https://discuss.huggingface.co/t/introducing-ryzova-alphi-v1-gemma-4-based-multimodal-ai-model-with-fp16-gguf/191474)

## 内容

Hello Hugging Face community! ![:waving_hand:](https://emoji.discourse-cdn.com/apple/waving_hand.png?v=16 ":waving_hand:")

We are introducing **Ryzova Alphi v1**, a publicly available AI model release from Ryzova, developed using **Google Gemma 4 E2B-it** as its foundation.

Alphi is part of Ryzova’s broader research into local-first AI, structured memory, adaptive intelligence, and agent-based systems.

### Model release

The Hugging Face repository includes:

* **FP16 Safetensors** model weights
* **F16 GGUF** for full-precision local inference
* **Q4\_K\_M, Q6\_K, and Q8\_0 GGUF** variants for different hardware requirements
* Gemma 4 multimodal architecture
* English and Sinhala as target languages

**Model repository:** [RyzovaTech/Alphi-v1 · Hugging Face](https://huggingface.co/RyzovaTech/Alphi-v1)

**Research archive DOI:** [RyzovaTech/Alphi-v1 · Hugging Face](https://doi.org/10.57967/hf/11373)

### Ryzova’s broader research direction

Beyond the neural model release, Ryzova is investigating several system-level capabilities:

* **Matrix Memory:** Structured and persistent memory systems
* **Growing Brain:** Reusable knowledge and capability development
* **Knowledge retrieval:** Retrieval-augmented information access
* **Agent tools:** Controlled tool execution and multi-step workflows

These are broader Ryzova runtime and research components. They should not be interpreted as capabilities independently verified or fully packaged within the downloadable GGUF weights.

### Current validation status

We have completed initial inference and compatibility diagnostics using:

* llama.cpp
* F16 GGUF inference
* LM-Evaluation Harness
* ARC-Easy and IFEval diagnostic samples

The initial diagnostic completed successfully. However, **full standardized benchmark scores are not yet available**, and we are not making comparative performance claims at this stage.

### Community feedback

We would appreciate feedback on:

* Local inference compatibility
* Gemma 4 model evaluation
* Quantized inference behavior
* Reproducible benchmarking
* English and Sinhala testing
* Potential integration with memory-augmented agents

We welcome technical discussion, reproducible test results, and constructive feedback.

Thank you for exploring Alphi!

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/introducing-ryzova-alphi-v1-gemma-4-based-multimodal-ai-model-with-fp16-gguf/191474)
