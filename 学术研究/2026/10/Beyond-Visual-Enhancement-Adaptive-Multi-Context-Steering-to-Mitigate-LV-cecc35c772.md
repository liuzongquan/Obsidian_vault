---
title: "Beyond Visual Enhancement: Adaptive Multi-Context Steering to Mitigate LVLM Hallucinations"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 84
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11907"
tags: ["AIMS", "LVLM幻觉", "多源引导"]
---

# Beyond Visual Enhancement: Adaptive Multi-Context Steering to Mitigate LVLM Hallucinations

提出免训练AIMS框架，自适应协调视觉、文本与生成上下文，减少LVLM物体幻觉。

[阅读原文](https://arxiv.org/abs/2610.11907)

## 内容

arXiv:2610.11907v1 Announce Type: cross
Abstract: Hallucination remains a significant challenge in Large Vision-Language Models (LVLMs). Existing training-free methods generally mitigate hallucinations through contrastive decoding or visual enhancement, often increasing the relative influence of visual evidence during generation. This raises a fundamental question: Can LVLMs dynamically regulate the contributions of different context sources to suppress hallucinations? In this work, we investigate and quantify how LVLMs coordinate multiple context sources during decoding and examine how this intrinsic behavior can guide hallucination mitigation. We find that LVLMs exhibit an intrinsic vision-attending tendency that can guide adaptive visual steering, while textual contexts can also contribute to hallucination mitigation. Motivated by these findings, we propose AIMS (Adaptive Information Multi-source Steering), a lightweight training-free framework that adaptively coordinates visual, prefilled textual, and generated contexts during decoding. Specifically, AIMS constructs compact prototypes for the three context domains and estimates their affinities with the current query to determine head-wise steering weights. The resulting multi-source steering direction is applied to the query representation, enabling adaptive context integration without additional model training or auxiliary forward passes. Extensive experiments across multiple LVLMs and decoding strategies demonstrate that AIMS effectively mitigates object hallucination while maintaining competitive general-purpose multimodal capabilities.
