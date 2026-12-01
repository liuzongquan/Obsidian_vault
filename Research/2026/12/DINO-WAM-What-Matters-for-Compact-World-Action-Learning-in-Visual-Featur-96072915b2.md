---
title: "DINO-WAM: What Matters for Compact World-Action Learning in Visual Feature Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41489"
tags: ["DINO-WAM", "世界动作模型", "LIBERO"]
---

# DINO-WAM: What Matters for Compact World-Action Learning in Visual Feature Space

提出DINO-WAM紧凑世界动作模型，在视觉特征空间联合学习动作与未来预测，LIBERO成功率97.6%。

[阅读原文](https://arxiv.org/abs/2611.41489)

## 内容

arXiv:2611.41489v1 Announce Type: new
Abstract: World-action models (WAMs) improve robot policies by augmenting action learning with future prediction, yet it remains unclear which design choices matter when future dynamics are modeled in pretrained visual feature spaces. We study this question through DINO-WAM, a compact WAM that simultaneously learns robot actions and future visual features using flow matching and a structured attention mask that keeps future prediction auxiliary to action generation. We systematically evaluate visual representation, context features, future-target viewpoint, target parameterization, temporal density, and action-world coupling. Our results show that masked future-feature supervision is more effective than direct joint generation, while absolute targets and dense near-term supervision provide the strongest performance. Despite using only 0.4B parameters and no embodied pretraining, DINO-WAM achieves 97.6\% average success on LIBERO, 74.4\% on zero-shot LIBERO-Plus, and improves real-world disassembly success from 68.3\% with an action-only baseline to 79.2\%.
