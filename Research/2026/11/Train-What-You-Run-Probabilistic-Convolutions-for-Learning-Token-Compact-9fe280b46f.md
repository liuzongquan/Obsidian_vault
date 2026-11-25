---
title: "Train What You Run: Probabilistic Convolutions for Learning Token Compaction in State Space Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33009"
tags: ["ProbConv", "token压缩", "状态空间模型"]
---

# Train What You Run: Probabilistic Convolutions for Learning Token Compaction in State Space Models

提出ProbConv在token压缩下计算精确期望卷积，改进Mamba等模型强压缩训练。

[阅读原文](https://arxiv.org/abs/2611.33009)

## 内容

arXiv:2611.33009v1 Announce Type: new
Abstract: Visual token compaction reduces inference cost by passing only selected image patches or video tokens to later layers. In sequence models with local convolutions, each removal changes which tokens are neighbors. Learning which tokens to keep therefore requires a training signal that accounts for the new neighborhoods. We introduce ProbConv, which computes the exact expected convolution before activation at a kept position under independent keep decisions. The operator is differentiable in the keep probabilities. With binary decisions, ProbConv and step gating reproduce the compacted Mamba block. Across image, vision--language and video backbones, ProbConv is strongest under strong compaction: its advantage over matched training controls grows as more tokens are removed. In Cobra, it also outperforms adaptations of published vision--language pruning methods at matched inference budgets. ProbConv also improves over matched zero-mask training in video frame selection and speech frame dropping. Our code is available at: https://github.com/gmum/probconv
