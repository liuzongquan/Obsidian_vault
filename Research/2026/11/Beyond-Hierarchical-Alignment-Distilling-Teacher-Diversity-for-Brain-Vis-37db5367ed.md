---
title: "Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36444"
tags: ["BHA", "脑视觉解码", "教师多样性"]
---

# Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding

BHA通过多视觉教师空间组合与共享脑视觉对齐，提升EEG和MEG的受试者内检索表现。

[阅读原文](https://arxiv.org/abs/2611.36444)

## 内容

arXiv:2611.36444v1 Announce Type: new
Abstract: Brain decoding typically aligns neural recordings with features from a pretrained vision model. To enrich this target, prior work aligns brain signals to multiple layers of a model, mirroring the visual hierarchy, or fuses features from several models. Both, however, distill into a single target space, whose similarity geometry need not retain the complementary structure that each teacher captures. We introduce BHA (Beyond Hierarchical Alignment) to learn shared brain-visual alignment while composing predictions across distinct visual spaces. BHA jointly learns the brain encoder and the fused visual target, allowing visual supervision to adapt to brain signals. To retain each teacher's structure, teacher-specific readouts additionally predict each teacher's own space. Learned weights compose their matching scores with the shared score, allowing complementary notions of visual similarity to contribute to retrieval. The same brain representation also drives reconstruction through semantic and spatial adapters into a pretrained generator. BHA improves within-subject retrieval on EEG and MEG, with gains persisting under reduced EEG training data. To examine what distinct visual spaces contribute, we analyze the learned representations and their matching behavior. Experts can assign opposing contributions to the same image regions, while learned model neurons exhibit semantic selectivity. These findings suggest that shared alignment can support distinct visual matching functions that can be composed for brain decoding.
