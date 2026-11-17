---
title: "Can AI Mature a Model's Geometry? Training-Free Weight Baking in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21310"
tags: ["无训练权重编辑", "潜空间几何", "分析模型"]
---

# Can AI Mature a Model's Geometry? Training-Free Weight Baking in LLMs

用分析模型读取冻结模型拓扑描述并提变换，经岭回归写入FFN权重，126次实验显示类别纯度上升。

[阅读原文](https://arxiv.org/abs/2611.21310)

## 内容

arXiv:2611.21310v1 Announce Type: cross
Abstract: Can an AI make a trained language model more mature, in the sense of a better organized latent space, by looking only at the geometry of that space? An analyst model reads a fixed-size digest of topological descriptors of the layers of a frozen target and proposes a transformation, which closed-form ridge regression writes into the feed-forward weights without gradient training. Using lightweight models, 126 runs show that category purity rose on unseen words and sentences, benchmark accuracy stayed within sampling error, and the analyst matched a category-aware heuristic with gentler edits. In a five-model round robin approach, 16 pairs raised purity and four left the target unchanged. The results provide a baseline for future work on LLM-guided, training-free model editing without using raw weights.
