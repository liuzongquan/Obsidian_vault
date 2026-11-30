---
title: "Learning High-Quality Pseudo-Labels for Point-Supervised Temporal Action Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35516"
tags: ["伪标签", "时序动作定位", "THUMOS14"]
---

# Learning High-Quality Pseudo-Labels for Point-Supervised Temporal Action Localization

提出先验引导初始化与共识引导精炼，提升点监督时序动作定位的伪标签质量，THUMOS14平均mAP达68.5%。

[阅读原文](https://arxiv.org/abs/2610.35516)

## 内容

arXiv:2610.35516v2 Announce Type: replace
Abstract: Point-supervised temporal action localization (PTAL) aims to recognize and localize action instances in untrimmed videos using only point-level annotations. Existing pseudo-label-based methods have made substantial progress in PTAL. However, confidence-based initialization overlooks well-localized proposals. The resulting pseudo-labels are then either kept fixed during detector training or refined without fully exploiting the original proposal pool, limiting supervision quality and detection performance. To learn high-quality pseudo-labels, we propose a framework comprising Prior-Guided Initialization (PGI) and Consensus-Guided Refinement (CGR). PGI combines proposal confidence with point-derived priors to establish instance-specific reliability for initial pseudo-label selection and candidate retention. CGR continually uses the retained original candidates to construct boundary targets, combining their consensus with evolving detector predictions to refine pseudo-labels throughout training. Experiments on four benchmarks demonstrate that our method achieves competitive detection performance compared with existing methods. In particular, our method achieves 68.5% average mAP over tIoU thresholds 0.1-0.7 on THUMOS14, surpassing PseR by 3.7 percentage points.
