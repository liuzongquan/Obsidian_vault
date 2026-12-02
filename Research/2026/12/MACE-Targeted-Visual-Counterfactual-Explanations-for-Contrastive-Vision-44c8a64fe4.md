---
title: "MACE: Targeted Visual Counterfactual Explanations for Contrastive Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37638"
tags: ["MACE", "反事实解释", "CLIP"]
---

# MACE: Targeted Visual Counterfactual Explanations for Contrastive Vision-Language Models

结合源-目标归因差异与自适应掩码扩展确定编辑区域，用CLIP引导扩散修复生成定向视觉反事实，编辑更小且目标类有效率高。

[阅读原文](https://arxiv.org/abs/2609.37638)

## 内容

arXiv:2609.37638v3 Announce Type: replace
Abstract: Existing CLIP explanations identify regions important to the model's predictions but do not show how to change them to obtain a different prediction. Visual counterfactual methods can be adapted to CLIP but do not exploit its vision-language representation. We introduce Mask-guided Adaptive Counterfactual Explanations (MACE), a method for generating targeted visual counterfactuals for CLIP zero-shot classification. MACE uses source-target attribution differences and adaptive mask expansion to determine where to edit, and CLIP-guided diffusion inpainting to determine how to edit. We evaluate MACE against strong existing visual counterfactual methods adapted to CLIP zero-shot classification. Across four datasets, multiple CLIP models, and both latent- and pixel-space diffusion generators, MACE achieves near-perfect target-class validity with smaller edits than competing methods. We further show that MACE's small edits often produce counterfactuals specific to the explained model, while larger editable regions increase cross-model validity. By controlling the editable region, MACE can thus navigate the trade-off between small, model-specific edits and more transferable counterfactuals.
