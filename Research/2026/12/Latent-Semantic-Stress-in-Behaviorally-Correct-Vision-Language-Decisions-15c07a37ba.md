---
title: "Latent Semantic Stress in Behaviorally Correct Vision-Language Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01531"
tags: ["S3E", "语义压力", "视觉语言模型"]
---

# Latent Semantic Stress in Behaviorally Correct Vision-Language Decisions

提出S3E诊断，在选项交换后仍答对的样本上探测隐藏状态，发现Qwen3-VL等模型存在顺序条件化的潜在语义压力。

[阅读原文](https://arxiv.org/abs/2612.01531)

## 内容

arXiv:2612.01531v1 Announce Type: new
Abstract: A multimodal model can answer correctly in both option orders and still react internally as if a semantically false alternative were destabilizing its decision. This hidden gap is invisible to accuracy, but consequential if the altered state participates in the final answer. We introduce S$^3$E (Structured Semantic Stress Evaluation), a public-benchmark diagnostic for exposing such latent semantic stress. S$^3$E conditions on items that remain correct after option swapping, probes the pre-answer hidden state, and compares minimally false alternatives with meaning-preserving, lexical, and image controls over a pre-specified upper-half layer band. Across SugarCrepe and Winoground, Qwen3-VL exhibits a distributed, strongly order-conditioned response despite unchanged correct choices. InternVL replicates it on SugarCrepe, whereas Gemma-3 shows only an order-balanced partial replication. With matched blank and shuffled controls, the response is consistently larger for the aligned image in both model families, which is inconsistent with a purely lexical artifact. Most importantly, directions estimated only on discovery items are functionally predictive: removing the paired stress direction on disjoint held-out items damages the correct-answer margin, and the effect remains in both orders and model families after projecting out order-specific local answer-readout axes. Correct behavior is therefore not an internal robustness certificate; it can conceal a decision-relevant sensitivity to semantic stress whose magnitude depends on visual alignment.
