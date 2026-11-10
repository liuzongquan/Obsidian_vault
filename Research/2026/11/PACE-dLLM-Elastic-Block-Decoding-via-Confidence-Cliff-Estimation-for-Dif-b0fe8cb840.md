---
title: "PACE-dLLM: Elastic Block Decoding via Confidence Cliff Estimation for Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26249"
tags: ["PACE-dLLM", "扩散语言模型", "块解码"]
---

# PACE-dLLM: Elastic Block Decoding via Confidence Cliff Estimation for Diffusion Language Models

提出PACE-dLLM用置信度悬崖估计自适应调整扩散语言模型块解码视野，在LLaDA和Dream上分别加速5.23倍和3.06倍。

[阅读原文](https://arxiv.org/abs/2609.26249)

## 内容

arXiv:2609.26249v2 Announce Type: replace
Abstract: Diffusion language models (dLLMs), such as LLaDA and Dream, have become competitive with autoregressive (AR) LLMs in generation quality while supporting native parallel decoding. A standard acceleration strategy is block-wise decoding, where each forward pass predicts a block of length B and commits high-confidence tokens. Confidence-threshold commitment adapts which tokens are accepted, but a fixed B still constrains the prediction scope. Existing horizon policies use manually chosen sizes, volatility statistics, or candidate-boundary scores. We instead use the model's own per-step confidence: in-window confidence typically follows a context-dependent cliff, providing a direct signal for adapting the look-ahead horizon. In this work, we propose PACE-dLLM, which refits this parametric cliff periodically in closed form, sets the next horizon at a shared confidence anchor, and retains confidence-threshold token commitment. Under a saturated-yield abstraction with iid, policy-independent monotone profiles, the oracle horizon is the smallest attaining maximal per-pass yield and improves the asymptotic forward-pass rate when fixed blocks undershoot it with positive probability. On four reasoning and code benchmarks across two open-source dLLM backbones, PACE-dLLM achieves the best average accuracy among the evaluated decoders on both backbones, with average throughput speedups of 5.23x on LLaDA and 3.06x on Dream (up to 8.52x on LLaDA MATH) over the unaccelerated semi-AR baseline, advancing the quality-throughput Pareto frontier.
