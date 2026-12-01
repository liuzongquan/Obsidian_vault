---
title: "Which Computations Drive Visual-to-Text Transfer? A Causal Ledger for Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38851"
tags: ["因果账本", "视觉语言模型", "可解释性"]
---

# Which Computations Drive Visual-to-Text Transfer? A Causal Ledger for Vision-Language Models

用互惠嵌套干预分解视觉信息进入文本状态的逐层贡献，发现两三个写手模块承担八成以上视觉效应。

[阅读原文](https://arxiv.org/abs/2611.38851)

## 内容

arXiv:2611.38851v1 Announce Type: new
Abstract: Vision-language models can incorporate visual evidence into text states, but how much each decoder block contributes to the answer-relevant visual effect remains difficult to quantify. We introduce reciprocal nested interventions that decompose a common image-conditioned answer effect into ordered block contributions. By replacing visual rows at successive decoder boundaries while retaining text states, we measure how much of the visual effect has entered text states by each depth. These contributions sum exactly to the total effect, yielding a layerwise ledger of cumulative transfer and residual visual dependence. Transfer is highly concentrated: just two writer blocks carry 83% and 71% of the total visual effect in Qwen3.5-0.8B and Qwen3.5-4B, respectively, and three carry 72% in LLaVA-1.5-7B. The ledger makes two predictions relevant to compression. Its causal closure predicts how early visual tokens can be evicted for short answers, while writer share prioritizes which blocks' K/V inputs to protect in BF16 under quantization. During generation, however, eviction at closure costs 18 pp on MMStar mathematics, because generated tokens still read the visual rows in late blocks. Freezing the rows at closure, which stops their updates but keeps them readable, recovers most of this loss, so closure marks where computation on visual rows can stop, not where they can be discarded.
