---
title: "TarCoNet: Target-conditioned contextual competition for surgical action triplet segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 62
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00924"
tags: ["TarCoNet", "手术三元组", "分割"]
---

# TarCoNet: Target-conditioned contextual competition for surgical action triplet segmentation

提出目标条件竞争网络TarCoNet，按可靠性重分配仪器查询的目标分歧，提升手术动作三元组分割的掩码-标签精度。

[阅读原文](https://arxiv.org/abs/2612.00924)

## 内容

arXiv:2612.00924v1 Announce Type: new
Abstract: Surgical action triplet segmentation assigns each instrument instance a mask and an instrument-verb-target (IVT) label. When similar instruments act on different targets within the same frame, their joint labels depend on context specific to each instance. We introduce TarCoNet, a target-conditioned competition network that preserves each instrument query's aggregate reliability-weighted target disagreement and redistributes it across competitors according to their reliability. Disagreement is computed from predicted target distributions, with foreground and non-null target probabilities providing the reliability weights. The reallocated weights combine competitors' attention maps into a spatial density that discounts contextual attention before renormalization, refining the final semantic representation from a single red-green-blue (RGB) frame. On ten CholecTriplet-Seg evaluation videos, TarCoNet improves pooled average precision (AP) for complete mask-IVT prediction by 1.59 and 0.80 points over a common-protocol Mask2Former-Triplet (M2F-Triplet) implementation under two training seeds. The same second-seed model gains 1.58 AP points over M2F-Triplet on eight additional videos from the dataset. Controlled comparisons support the proposed combination of target-conditioned query strength and reliability-based spatial allocation for instance-level semantic refinement.
