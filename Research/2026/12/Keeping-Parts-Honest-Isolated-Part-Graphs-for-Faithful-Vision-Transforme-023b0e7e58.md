---
title: "Keeping Parts Honest: Isolated Part Graphs for Faithful Vision Transformer Explanations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22853"
tags: ["部件图", "ViT解释", "忠实性"]
---

# Keeping Parts Honest: Isolated Part Graphs for Faithful Vision Transformer Explanations

提出隔离部件图分类器，每个部件仅由自身图块编码以避免注意力泄漏，在11个基准上兼顾准确率与忠实解释。

[阅读原文](https://arxiv.org/abs/2611.22853)

## 内容

arXiv:2611.22853v2 Announce Type: replace
Abstract: Part and prototype-based explanations for Vision Transformers (ViTs) present a decision as evidence from individual image regions. However, self-attention mixes information across patches, so part-level features absorb context from the whole image and consequently fail to faithfully reflect the decision. We show that existing interpretable ViT classifiers depend heavily on this leakage: when each explained region is encoded in isolation, their accuracy collapses, and retraining them under isolation recovers only part of the lost accuracy. We propose a classifier that represents each image as a graph of isolated parts. Each part is encoded only from its own patches by a ViT whose last blocks are fine-tuned under isolation, preventing evidence leakage from elsewhere in the image. Parts are discovered without annotation and refined hierarchically through their sub-parts, making them more consistent and stable across images than those of competing methods. Each edge is computed from part pairs, and recovers evidence that attention previously shared across the object without affecting the parts. Matching the image graph to a learned prototype graph per class makes the prediction a direct combination of node and edge similarities, each computed only from the patches it is credited to, so every explanation is faithful by construction. Across 11 fine-grained and general-object benchmarks, our method exceeds the accuracy of existing explainable methods that rely on leakage, while providing explanations that reflect what the model actually uses.
