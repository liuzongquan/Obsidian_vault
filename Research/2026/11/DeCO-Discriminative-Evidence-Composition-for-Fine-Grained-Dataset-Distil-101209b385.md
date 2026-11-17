---
title: "DeCO: Discriminative Evidence Composition for Fine-Grained Dataset Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.25480"
tags: ["DeCO", "数据集蒸馏", "细粒度分类"]
---

# DeCO: Discriminative Evidence Composition for Fine-Grained Dataset Distillation

提出DeCO，用TransFG注意力筛选判别性区域并拼成网格图像，压缩细粒度数据集。

[阅读原文](https://arxiv.org/abs/2608.25480)

## 内容

arXiv:2608.25480v2 Announce Type: replace
Abstract: Dataset distillation compresses a large training set into a compact synthetic set while preserving its downstream utility. However, existing methods primarily preserve global image statistics and may overlook the localized evidence essential for fine-grained visual classification (FGVC), such as object parts, subtle textures, and region-specific structures. We formulate fine-grained dataset distillation as budgeted discriminative-evidence preservation and propose Discriminative Evidence Composition (DeCO). DeCO uses attention rollout from a pretrained TransFG teacher to identify informative patches, applies spatial diversification to reduce redundant coverage, and organizes the resulting regions into class-wise evidence banks. Multiple same-class regions are then packed into compact grid-composed images. The teacher is used only for dataset construction, whereas downstream students are trained with standard hard-label supervision without teacher logits. Experiments on CUB-200-2011, FGVC-Aircraft, and Stanford Cars show that DeCO consistently outperforms representative coreset and dataset-distillation baselines under different IPC budgets.
