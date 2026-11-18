---
title: "Keeping Parts Honest: Isolated Part Graphs for Faithful Vision Transformer Explanations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22853"
tags: ["孤立部件图", "ViT可解释性", "证据泄漏"]
---

# Keeping Parts Honest: Isolated Part Graphs for Faithful Vision Transformer Explanations

指出自注意力使部件级解释泄漏全局上下文，提出仅编码自身patch的孤立部件图分类器，使解释在构造上忠实。

[阅读原文](https://arxiv.org/abs/2611.22853)

## 内容

arXiv:2611.22853v1 Announce Type: new
Abstract: Part and prototype-based explanations for Vision Transformers (ViTs) present a decision as evidence from individual image regions. However, self-attention mixes information across patches, so part-level features absorb context from the whole image and consequently fail to faithfully reflect the decision. We show that existing interpretable ViT classifiers depend heavily on this leakage: when each explained region is encoded in isolation, their accuracy collapses, and retraining them under isolation recovers only part of the lost accuracy. We propose a classifier that represents each image as a graph of isolated parts. Each part is encoded only from its own patches by a ViT whose last blocks are fine-tuned under isolation, preventing evidence leakage from elsewhere in the image. Parts are discovered without annotation and refined hierarchically through their sub-parts, making them more consistent and stable across images than those of competing methods. Each edge is computed from part pairs, and recovers evidence that attention previously shared across the object without affecting the parts. Matching the image graph to a learned prototype graph per class makes the prediction a direct combination of node and edge similarities, each computed only from the patches it is credited to, so every explanation is faithful by construction. Across 11 fine-grained and general-object benchmarks, our method exceeds the accuracy of existing explainable methods that rely on leakage, while providing explanations that reflect what the model actually uses.
