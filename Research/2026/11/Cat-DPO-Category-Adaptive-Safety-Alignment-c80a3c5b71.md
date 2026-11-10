---
title: "Cat-DPO: Category-Adaptive Safety Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.17299"
tags: ["Cat-DPO", "安全对齐", "分类别约束"]
---

# Cat-DPO: Category-Adaptive Safety Alignment

提出Cat-DPO，为每个危害类别设自适应安全边际，降低类别间安全方差。

[阅读原文](https://arxiv.org/abs/2604.17299)

## 内容

arXiv:2604.17299v4 Announce Type: replace-cross
Abstract: Aligning large language models with human preferences must balance two competing goals: responding helpfully to legitimate requests and reliably refusing harmful ones. Most preference-based safety alignment methods collapse safety into a single scalar that is applied uniformly to every preference pair. The result is a model that appears safe on average but remains relatively unsafe in a minority of harm categories. We cast safety alignment as a per-category constrained optimization problem and derive Cat-DPO, a direct-preference-optimization algorithm with a separate adaptive safety margin for each harm category. The margin tightens when the model still produces unsafe responses in a category and relaxes once the model catches up, so the training signal tracks each category's current difficulty rather than averaging across a single global rate. Across two LLM backbones and six preference-learning baselines, Cat-DPO improves aggregate helpfulness and harmlessness and compresses per-category safety variance and the best-to-worst gap, offering a drop-in per-category refinement of direct preference safety alignment.
