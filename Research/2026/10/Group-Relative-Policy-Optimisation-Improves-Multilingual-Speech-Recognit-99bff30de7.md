---
title: "Group Relative Policy Optimisation Improves Multilingual Speech Recognition in Low-Resource Languages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30663"
tags: ["SunflowerASR", "GRPO", "低资源语音识别"]
---

# Group Relative Policy Optimisation Improves Multilingual Speech Recognition in Low-Resource Languages

用GRPO微调Whisper-large-v3覆盖51种非洲语言，在AfriVox-v2与SimbaBench取得最佳WER。

[阅读原文](https://arxiv.org/abs/2610.30663)

## 内容

arXiv:2610.30663v1 Announce Type: new
Abstract: Autoregressive encoder-decoder speech recognition models trained with teacher forcing can suffer from exposure bias, limiting their ability to recover from their own prediction errors at inference time. Recent work has shown that reinforcement learning with Group Relative Policy Optimisation (GRPO) improves speech recognition in major languages with LLM-based models. We extend this line of work to smaller, non-LLM encoder-decoder ASR models, using Whisper-large-v3 as a case study across 51 African languages. The benefits of this approach are most pronounced when training data is scarce or when input audio is noisy or degraded. Our resulting model, SunflowerASR, achieves the best published macro-averaged WER on the AfriVox-v2 (0.227) and SimbaBench (0.372) benchmarks, and is publicly available.
