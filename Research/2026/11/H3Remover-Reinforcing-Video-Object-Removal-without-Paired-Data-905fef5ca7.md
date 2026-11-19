---
title: "H3Remover: Reinforcing Video Object Removal without Paired Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24633"
tags: ["H3Remover", "视频物体移除", "强化学习"]
---

# H3Remover: Reinforcing Video Object Removal without Paired Data

提出H3Remover，用深度变化、背景几何与外观三类奖励强化MiniMax-H3 Base Ref2VA，无需成对无物体数据即可做视频物体移除。

[阅读原文](https://arxiv.org/abs/2611.24633)

## 内容

arXiv:2611.24633v1 Announce Type: cross
Abstract: Pretrained video editors possess rich removal and completion priors, yet may retain targets or alter unrelated content. We present H3Remover, which reinforces MiniMax-H3 Base Ref2VA for video object removal without paired object-free training targets. To discourage superficial edits such as recoloring, a target-removal reward favors calibrated depth changes consistent with revealing farther content. To limit unintended scene changes, a background-geometry reward encourages preservation of relative depth ordering. To preserve background appearance without retaining unwanted shadows or reflections, an appearance reward constrains RGB changes in source-derived protected regions while exempting targets and estimated effects. Frozen HPSv3 complements these constraints with perceptual-quality feedback for synthesized content. Evaluation regions remain fixed across candidates, and DiffusionART optimizes LoRA adapters with the backbone frozen. Experiments show substantial reconstruction gains over original H3, with qualitative comparisons demonstrating more effective object removal and better preservation of surrounding scene content.
