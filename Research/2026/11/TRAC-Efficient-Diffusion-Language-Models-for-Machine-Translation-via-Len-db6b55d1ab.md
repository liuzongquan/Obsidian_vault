---
title: "TRAC: Efficient Diffusion Language Models for Machine Translation via Length-Aware Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25643"
tags: ["TRAC", "扩散翻译", "长度感知解码"]
---

# TRAC: Efficient Diffusion Language Models for Machine Translation via Length-Aware Decoding

免训练自适应解码按源长设定目标长度并提前确定稳定中置信token，较Fast-dLLM快1.9-2.2倍。

[阅读原文](https://arxiv.org/abs/2611.25643)

## 内容

arXiv:2611.25643v1 Announce Type: new
Abstract: Machine translation with large language models requires both high translation quality and low generation latency. Accelerating translation while preserving quality is therefore essential for practical deployment. Diffusion large language models (dLLMs) can generate tokens at arbitrary target positions through iterative denoising, offering a new paradigm for parallel translation beyond sequential autoregressive decoding. However, existing methods still incur redundant computation: fixed target generation lengths waste computation on unused positions, while confidence-only commitment delays medium-confidence tokens whose predictions have largely stabilized. To address these issues, we propose TRAC, a training-free adaptive decoding method for diffusion machine translation. TRAC adapts the target generation length using source length and translation direction, with a conservative fallback to the maximum length for empty or unusually short outputs. It preserves high-confidence commitment while identifying temporally stable medium-confidence tokens for early commitment using cross-step top-1 persistence and approximate Jensen-Shannon divergence over Top-$K$ distributions. On bidirectional Chinese-English translation across FLORES-200, WMT23, and NTREX-128, TRAC reduces model forward calls by 24.9% to 36.8% and achieves sentence-level generation speedups of 1.91 to 2.19 times over Fast-dLLM, with only a 0.02-point decrease in macro-average COMET. These results demonstrate that adaptive generation lengths and stability-aware token commitment improve the efficiency of diffusion machine translation.
