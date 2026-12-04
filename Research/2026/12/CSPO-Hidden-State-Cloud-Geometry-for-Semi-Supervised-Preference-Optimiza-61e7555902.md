---
title: "CSPO: Hidden-State Cloud Geometry for Semi-Supervised Preference Optimization in LLM Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01014"
tags: ["CSPO", "偏好优化", "隐状态几何"]
---

# CSPO: Hidden-State Cloud Geometry for Semi-Supervised Preference Optimization in LLM Reasoning

利用隐状态点云几何从少量标注挖掘偏好对，GSM8K与MATH最多提升4.49和4.19点。

[阅读原文](https://arxiv.org/abs/2608.01014)

## 内容

arXiv:2608.01014v3 Announce Type: replace-cross
Abstract: Preference optimization improves mathematical reasoning in large language models (LLMs), yet building reliable preference pairs typically requires costly external supervision. We investigate whether preference supervision can instead be derived from a model's internal representation geometry in a semi-supervised setting. Across distinct math problems, reasoning trajectories form global point clouds in which correct solutions cluster more densely and merge into connected components at smaller distance scales than incorrect ones. Leveraging this structure, we propose Cloud-guided Semi-supervised Preference Optimization (CSPO). From a small labeled set, CSPO embeds verified correct and incorrect rollouts by the normalized mean of their final-layer response-token hidden states and samples multiple pairs of correct and incorrect reference clouds. To mine preference pairs on a much larger unlabeled set, CSPO samples multiple rollouts per unlabeled problem and scores each one against these labeled reference clouds, contrasting its soft k-nearest-neighbor proximity to early connected components in the correct versus incorrect clouds. For each unlabeled problem, majority voting over sampled answers selects the preferred and rejected answers, while the cloud score chooses the highest-scoring majority trajectory and lowest-scoring minority trajectory and retains only pairs with the largest score gap. Across four model settings on GSM8K and MATH-Numeric, CSPO outperforms strong semi-supervised baselines by up to 4.49 and 4.19 percentage points, respectively, using far fewer pairs than an external reward model. Pair-level diagnostics confirm that CSPO preserves correctness reliability while more cleanly separating well-formed chosen trajectories from incomplete, repetitive, or corrupted rejections.
