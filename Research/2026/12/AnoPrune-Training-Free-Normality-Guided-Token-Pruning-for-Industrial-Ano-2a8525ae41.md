---
title: "AnoPrune: Training-Free Normality-Guided Token Pruning for Industrial Anomaly QA"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05432"
tags: ["AnoPrune", "token剪枝", "异常问答"]
---

# AnoPrune: Training-Free Normality-Guided Token Pruning for Industrial Anomaly QA

提出免训练AnoPrune，按正常特征记忆剪枝token，仅保留13.4%视觉token且推理快1.64倍。

[阅读原文](https://arxiv.org/abs/2612.05432)

## 内容

arXiv:2612.05432v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) enable flexible industrial anomaly question answering through their general reasoning. However, subtle defects challenge their performance. Existing approaches therefore either fine-tune MLLMs on anomaly-specific data or augment frozen models with detector-generated evidence. Retraining is costly as products change, while additional evidence further lengthens inputs already dominated by thousands of visual tokens. We take the opposite direction: rather than adding to the input, we remove what is merely normal. We propose AnoPrune, a training-free token pruning method that keeps the query-image tokens deviating most from a memory of normal features. The memory decides which tokens remain but is never added to the input. Generic token compression methods judge tokens only from the input itself and often discard small defects. Our method instead rests on the intuition that a defect is defined not by how much it stands out, but by how far it departs from normal appearance. On MMAD with Qwen2.5-VL-7B, AnoPrune keeps only 13.4% of the visual tokens and runs 1.64x faster. It still outperforms the full input and the evaluated evidence-augmented systems. These gains are consistent across four frozen MLLMs, raising average accuracy by 2.4 to 4.8 points.
