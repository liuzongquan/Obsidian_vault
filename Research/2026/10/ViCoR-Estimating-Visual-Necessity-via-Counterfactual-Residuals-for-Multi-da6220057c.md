---
title: "ViCoR: Estimating Visual Necessity via Counterfactual Residuals for Multimodal Medical Data Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25202"
tags: ["ViCoR", "医学VLM", "数据选择"]
---

# ViCoR: Estimating Visual Necessity via Counterfactual Residuals for Multimodal Medical Data Selection

ViCoR用反事实残差估计视觉必要性，20%子集取得最佳平均表现。

[阅读原文](https://arxiv.org/abs/2610.25202)

## 内容

arXiv:2610.25202v1 Announce Type: cross
Abstract: Medical vision-language models often exhibit hidden stratification, where high overall performance masks failures on subtle visual findings and overlapping clinical conditions. We trace this failure mode to modality imbalance during fine-tuning, where strong linguistic priors can suppress visually grounded learning and induce plausible but weakly grounded rationales. Existing data selection methods usually score image-text pairs as holistic units, without separating visually necessary samples from shortcut-solvable ones. To address this problem, we propose ViCoR, a counterfactual-residual-based data selection method for Med-VLM fine-tuning. ViCoR estimates visual necessity through image-dependent optimization residuals, calibrates the resulting scores with medical supervision compatibility, and constructs a diversity-aware fine-tuning subset. Across two backbones, four external generalization benchmarks, and one multi-disease robustness benchmark, ViCoR-selected 20\% subsets achieve the strongest average performance compared with full-data fine-tuning and selection baselines. Gradient-level analysis and perturbation audits further show that ViCoR enriches image-dependent training signals and strengthens image-level and evidence-region dependence. The code will be available at https://github.com/htgan-ai/ViCoR.
