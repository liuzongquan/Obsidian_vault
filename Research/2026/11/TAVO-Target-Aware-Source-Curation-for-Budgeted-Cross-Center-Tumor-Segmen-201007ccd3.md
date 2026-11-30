---
title: "TAVO: Target-Aware Source Curation for Budgeted Cross-Center Tumor Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36876"
tags: ["TAVO", "肿瘤分割", "跨中心"]
---

# TAVO: Target-Aware Source Curation for Budgeted Cross-Center Tumor Segmentation

TAVO按目标与预算自适应选择外部源病例，在BraTS和MAMA-MIA跨中心肿瘤分割提升Dice。

[阅读原文](https://arxiv.org/abs/2611.36876)

## 内容

arXiv:2611.36876v1 Announce Type: new
Abstract: Tumor segmentation at a new clinical center often relies on a small labeled target set and a heterogeneous pool of annotated external cases. Because tumor labels are costly and imaging protocols, patient populations, and tumor appearances vary across centers, using all external cases can increase training cost and induce negative transfer. We introduce Target-Aware Valuation Optimization (TAVO), a model-external source-curation framework for budgeted cross-center tumor segmentation. Given a source-case budget \(B\), TAVO adaptively combines target similarity, gradient compatibility, source coverage, and diversity by normalizing heterogeneous criterion scores into a common rank space and learning target- and budget-specific simplex weights from held-out target validation utility. The selected top-\(B\) cases enter standard segmentation training without changing the architecture, loss, or inference. We evaluate TAVO on BraTS 2021 and MAMA-MIA, two multicenter MRI tumor-segmentation benchmarks covering eight held-out target centers or domains, with OfficeHome as a compact cross-task control. At a 150-case source budget, TAVO improves target-averaged Dice over the strongest fixed selector by 1.0 points on BraTS and 1.9 points on MAMA-MIA, and over the strongest budget-matched adaptation baseline by 1.0 and 2.2 points, respectively. These results show that target- and budget-adaptive source curation can be more reliable than fixed selection rules and can outperform Target + Full Source while using substantially fewer external cases during final training. Code is available at https://github.com/francischen0724/TAVO.
