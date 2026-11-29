---
title: "Open-Menu Models (OMM): hobbyist experiment on 0-prompt-token tool selection & silent steering (Qwen2.5-0.5B & SmolLM3-3B)"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-11-30T02:24:10+08:00"
link: "https://discuss.huggingface.co/t/open-menu-models-omm-hobbyist-experiment-on-0-prompt-token-tool-selection-silent-steering-qwen2-5-0-5b-smollm3-3b/192856"
tags: ["Open-Menu Models", "工具选择", "Qwen2.5-0.5B"]
---

# Open-Menu Models (OMM): hobbyist experiment on 0-prompt-token tool selection & silent steering (Qwen2.5-0.5B & SmolLM3-3B)

爱好者实验OMM：在冻结骨干上加载S2/B1/R_in三个模块，实现0 prompt token的菜单外工具选择，Qwen2.5-0.5B未见工具16选1达92.6% Top-1、静默行为引导97.2%。

[阅读原文](https://discuss.huggingface.co/t/open-menu-models-omm-hobbyist-experiment-on-0-prompt-token-tool-selection-silent-steering-qwen2-5-0-5b-smollm3-3b/192856)

## 内容

Sharing a small hobbyist experiment I’ve been tinkering with, **Open-Menu Models (OMM)**, along with the code, raw logs, and two custom adapter checkpoints (`omm-12a-qwen2.5-0.5b` and `omm-h3b-smollm3-3b`, both uploaded on my Hugging Face profile).

I basically thought: Looking at a single forward pass, an LLM is basically a special case of a System-1 decision model, just one whose menu is permanently fixed to its token vocabulary. System-1 decision models can choose over much broader option spaces, but they typically only run a single forward pass.

This project was my attempt to poke at the overlap: what happens if you give an open-menu decision model an autoregressive loop, so it can choose between writing regular tokens *or* selecting from arbitrary non-token options at runtime, without spending prompt tokens to list the menu?

### How it’s wired

Three small trainable modules attached to a frozen backbone (`Qwen2.5-0.5B` and `SmolLM3-3B-Base`):

* **S2:** Replaces softmax over `W_vocab` with independent calibrated sigmoids, giving native `P(NULL)` abstention so non-token options can compete without fighting softmax normalization.
* **B1:** A disjoint top-6-layer Option-LoRA encoder that encodes arbitrary runtime option descriptions using **0 menu prompt tokens**.
* **R\_in:** Projects the selected option vector into a single continuous input embedding slot before continuing autoregressive decoding.

### What worked in isolation

* **Unseen tool selection (94 held-out Glaive tools, 16-way):** `92.6%` Top-1 on Qwen2.5-0.5B (`91.6% ± 2.5%` across 3 seeds) and `85.7%` on SmolLM3-3B, with `0` menu prompt tokens and exact order invariance.
* **Silent behavioral steering (6 modes, 0 text cues, unseen descriptions):** `97.2%` diagonal pass rate on Qwen2.5-0.5B and `99.0%` on SmolLM3-3B (`0.0%` off-diagonal and causality controls).

### What broke / failed

* **Autonomous closed-loop (`M4` — FAIL):** Missed the pre-registered gate on both backbones (`69.3%` on Qwen / `68.3%` on SmolLM3, trailing a matched prompted LoRA baseline) due to a seen-vs-unseen logit calibration shift.
* **Multi-turn KV-cache haunting:** Leaving the `R_in` slot inside Turn 1’s KV cache causes empty `<EOS>` outputs on Turn 2 (`+18.3 pp` / `+22.7 pp`) unless that single slot is evicted at turn boundaries.
* **Large-menu `P(NULL)` drift:** Scaling from `M = 16` to `94` options degrades naive `clip(1 - Σp)` abstention.

### Transparency note

Most of the implementation and writeup were built with AI assistance, and I’m not claiming anything SOTA or production-ready here. check the raw logs and JSONs over any summary. I just wanted to finish testing this last piece of the idea and put it out in the open rather than leaving it in a local folder. Feel free to poke holes in it, build on it, or ignore it completely.

Code, full report (`OMM_REPORT.md`), raw logs, and MIT-licensed weights:

Repository
[Techburst36/Decisions-Open-Menu-Models](https://github.com/Techburst36/Decisions-Open-Menu-Models)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/5/7/5736eb0716f8a31286384422e7db4de4a97c1375_2_690x344.png)

### [GitHub - Techburst36/Decisions-Open-Menu-Models: Decisions: Open-Menu Model (OMM) architecture —...](https://github.com/Techburst36/Decisions-Open-Menu-Models)

Decisions: Open-Menu Model (OMM) architecture — experiments, logs, and weights.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-menu-models-omm-hobbyist-experiment-on-0-prompt-token-tool-selection-silent-steering-qwen2-5-0-5b-smollm3-3b/192856)
