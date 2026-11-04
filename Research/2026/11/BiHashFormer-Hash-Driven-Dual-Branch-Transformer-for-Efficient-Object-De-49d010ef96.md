---
title: "BiHashFormer: Hash-Driven Dual-Branch Transformer for Efficient Object Detection in HRW Shots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.39937"
tags: ["BiHashFormer", "哈希注意力", "目标检测"]
---

# BiHashFormer: Hash-Driven Dual-Branch Transformer for Efficient Object Detection in HRW Shots

论文提出哈希驱动的双分支 Transformer，PANDA 上减少 37.5% 骨干 FLOPs 且 AP50 达 81.0。

[阅读原文](https://arxiv.org/abs/2610.39937)

## 内容

arXiv:2610.39937v3 Announce Type: replace
Abstract: Recent advances in gigapixel-level imaging have brought High-Resolution Wide shots to the forefront of research. However, these images present significant challenges: extreme sparsity of foreground, gigapixel-level resolutions and interleaving of foreground and background. This causes traditional detectors and attention mechanisms to be hindered by background, resulting in inefficiency and inaccuracy. To tackle this problem, we propose BiHashFormer, a dual sparsified branch transformer built on hashing. RoI Selector will predict the foreground proportion for top-k selecting target-containing windows. The compression branch processes windows selected and refines attention into HashAttention by discarding half of the key-value pairs, reducing cost and improving efficiency. The compensation branch uses HashMiner to perform low-cost hash searches in the remaining regions, recovering features of missed objects. Experiments confirm that the selection relationship in HashAttention is one-way and reveal the preference of different queries for keys. In experiments on the gigapixel benchmark PANDA, BiHashFormer reduces 37.5% backbone FLOPs while improving AP50 to 81.0%. Moreover, this parallel dual-branch structure allows the model to avoid inference delays caused by inter-branch dependencies, while achieving much greater stability than single-branch models, specially with low rates of RoI selection.
