---
title: "Flow-Guided Target-Space Alignment via Path Consistency"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09863"
tags: ["FlowAlign", "流匹配", "多模态对齐"]
---

# Flow-Guided Target-Space Alignment via Path Consistency

提出FlowAlign将条件流匹配作为训练时对齐信号，在合成数据、单细胞多组学与图文对齐实验中改善实例级对应。

[阅读原文](https://arxiv.org/abs/2611.09863)

## 内容

arXiv:2611.09863v1 Announce Type: new
Abstract: Many multimodal alignment problems require mapping a source modality into a fixed space defined by a target modality, where the target space is not merely an intermediate embedding but is used directly for downstream analysis. In this setting, successful alignment should preserve both the global structure of the target distribution and the instance-level correspondence observed in paired source--target training data. Existing objectives typically address only part of this goal: contrastive losses encourage relative similarity, distribution-matching losses improve marginal agreement, and pointwise regression fits each source sample to its paired target without explicitly modeling target-space path geometry. We propose FlowAlign, a flow-guided target-space alignment method that repurposes conditional flow matching as a training-time alignment signal rather than an inference-time transport model. FlowAlign uses the learned flow field to guide the alignment of source-side representations with the fixed target space, encouraging them to preserve paired correspondence while remaining compatible with the global target-space structure. We further provide theoretical analysis showing how FlowAlign helps improve paired correspondence by controlling endpoint accuracy and capturing local target-space geometry. Experiments on synthetic data, paired single-cell multiome benchmarks, and image--text alignment demonstrate that FlowAlign improves instance level correspondence while preserving target-space structure across different modality settings.
