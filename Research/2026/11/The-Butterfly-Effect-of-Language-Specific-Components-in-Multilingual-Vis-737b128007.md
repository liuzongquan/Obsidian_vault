---
title: "The Butterfly Effect of Language-Specific Components in Multilingual Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35792"
tags: ["MVP-Steer", "多语言VLM", "幻觉降低"]
---

# The Butterfly Effect of Language-Specific Components in Multilingual Vision-Language Models

提出免训练MVP-Steer校正多语言VLM隐藏状态，最高降低13.8%幻觉。

[阅读原文](https://arxiv.org/abs/2611.35792)

## 内容

arXiv:2611.35792v1 Announce Type: cross
Abstract: Multilingual vision-language models exhibit cross-lingual disparities in hallucination, even when the image and question semantics remain unchanged. We hypothesize that small language-dependent deviations in hidden states accumulate during autoregressive decoding, progressively weakening visual grounding. Motivated by this butterfly effect, we propose Multilingual Visually Protected Language-Residual Steering (MVP-Steer), a training-free method that applies lightweight hidden-state corrections throughout generation. We decompose hidden representations into language centroids, cross-lingually shared semantics, visually sensitive components, and language-dependent residuals. During decoding, we selectively attenuate non-shared residuals while protecting language identity, shared semantics, and visual information. Across three VLMs, ten languages, and three benchmarks, MVP-Steer reduces hallucination by up to 13.8% while preserving generation quality, achieving a better trade-off than existing training-free methods. Further analysis shows that frequent small corrections achieve a more favorable balance between hallucination reduction and visual coverage than sparse interventions under matched perturbation energy, supporting the proposed butterfly-effect mechanism.
